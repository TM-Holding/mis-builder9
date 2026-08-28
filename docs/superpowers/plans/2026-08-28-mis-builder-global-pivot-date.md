# MIS Builder Global Pivot Date Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a new Odoo 19 extension module, `mis_builder_global_pivot_date`, that centralizes the "pivot date" used by every `mis.report.instance` behind one singleton record, auto-reset monthly to the 1st of the current month, with manual override support.

**Architecture:** A new singleton model `mis.report.global.date` holds one `date` field. `mis.report.instance` gets a new required `global_date_id` Many2one to that singleton, and its `_compute_pivot_date` method is fully overridden (new `@api.depends`) to read the pivot date from the singleton instead of the per-instance `date` field. A monthly `ir.cron` resets the singleton to the 1st of the current month. No file in the core `mis_builder` module is modified — everything lives in the new module (spec requirement: no upstream conflicts).

**Tech Stack:** Odoo 19 (Python 3, `odoo` ORM), OCA module conventions already used in this repo (see `mis_builder_budget` as reference for module layout).

## Global Constraints

- Odoo version: **19.0** (manifest version prefix `19.0.x.x.x`, matching `mis_builder`'s own `19.0.1.2.0`).
- License: `AGPL-3` (matches `mis_builder`).
- Depends only on `mis_builder` (no new external dependency).
- No modification of any file under `mis_builder/` (core) — extension module only.
- Security groups: reuse `account.group_account_manager` (write) and `base.group_user` (read), exactly as `mis_builder`'s own `ir.model.access.csv` does for `mis.report.instance`.
- Translation calls use `self.env._(...)` (the convention already used in `mis_builder/models/mis_report_instance.py`), never a bare `_()`.

---

## File Structure

```
mis_builder_global_pivot_date/
    __init__.py                              # imports models, defines _post_init_hook
    __manifest__.py
    models/
        __init__.py
        mis_report_global_date.py            # singleton model
        mis_report_instance.py               # _inherit, global_date_id + _compute_pivot_date override
    security/
        ir.model.access.csv
    data/
        mis_report_global_date_data.xml      # initial singleton record
        ir_cron.xml                          # monthly reset cron
    views/
        mis_report_global_date_views.xml     # form view + server action + menu
        mis_report_instance_views.xml        # hides the now-unused "date" field
    readme/
        DESCRIPTION.md
    tests/
        __init__.py
        test_mis_report_global_date.py
```

---

### Task 1: Module skeleton and singleton model

**Files:**
- Create: `mis_builder_global_pivot_date/__init__.py`
- Create: `mis_builder_global_pivot_date/__manifest__.py`
- Create: `mis_builder_global_pivot_date/models/__init__.py`
- Create: `mis_builder_global_pivot_date/models/mis_report_global_date.py`
- Create: `mis_builder_global_pivot_date/security/ir.model.access.csv`
- Create: `mis_builder_global_pivot_date/tests/__init__.py`
- Test: `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py`

**Interfaces:**
- Produces: model `mis.report.global.date` with field `date` (Date, required); classmethod-style `_get_singleton(self)` returning the single record (creating it if absent); `create()` override that raises `UserError` if a second record would exist. These are consumed by Task 3 and Task 4.

- [ ] **Step 1: Write the failing tests**

Create `mis_builder_global_pivot_date/tests/__init__.py`:

```python
from . import test_mis_report_global_date
```

Create `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py`:

```python
# License AGPL-3.0 or later (https://www.gnu.org/licenses/agpl.html).

from odoo import fields
from odoo.exceptions import UserError
from odoo.tests import common


class TestMisReportGlobalDate(common.TransactionCase):
    def setUp(self):
        super().setUp()
        self.global_date_model = self.env["mis.report.global.date"]

    def test_get_singleton_creates_one_if_missing(self):
        self.assertEqual(self.global_date_model.search_count([]), 0)
        singleton = self.global_date_model._get_singleton()
        self.assertEqual(self.global_date_model.search_count([]), 1)
        expected = fields.Date.context_today(singleton).replace(day=1)
        self.assertEqual(singleton.date, expected)

    def test_get_singleton_returns_existing_record(self):
        first = self.global_date_model._get_singleton()
        second = self.global_date_model._get_singleton()
        self.assertEqual(first, second)

    def test_create_second_record_raises(self):
        self.global_date_model._get_singleton()
        with self.assertRaises(UserError):
            self.global_date_model.create({"date": "2026-01-01"})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -i mis_builder_global_pivot_date`
Expected: FAIL / module not found (the module doesn't exist yet).

- [ ] **Step 3: Write the module skeleton and model**

Create `mis_builder_global_pivot_date/__manifest__.py`:

```python
# License AGPL-3.0 or later (https://www.gnu.org/licenses/agpl.html).

{
    "name": "MIS Builder Global Pivot Date",
    "version": "19.0.1.0.0",
    "category": "Reporting",
    "summary": "Centralize the pivot date of all MIS Builder reports",
    "author": "TM Holding",
    "website": "https://github.com/TM-Holding/mis-builder9",
    "depends": ["mis_builder"],
    "data": [
        "security/ir.model.access.csv",
    ],
    "installable": True,
    "application": False,
    "license": "AGPL-3",
}
```

Create `mis_builder_global_pivot_date/__init__.py`:

```python
from . import models
```

Create `mis_builder_global_pivot_date/models/__init__.py`:

```python
from . import mis_report_global_date
```

Create `mis_builder_global_pivot_date/models/mis_report_global_date.py`:

```python
# License AGPL-3.0 or later (https://www.gnu.org/licenses/agpl.html).

from odoo import api, fields, models
from odoo.exceptions import UserError


class MisReportGlobalDate(models.Model):
    _name = "mis.report.global.date"
    _description = "MIS Builder Global Pivot Date"

    date = fields.Date(
        string="Global pivot date",
        required=True,
        default=lambda self: fields.Date.context_today(self).replace(day=1),
    )

    @api.model_create_multi
    def create(self, vals_list):
        if self.search_count([]) + len(vals_list) > 1:
            raise UserError(
                self.env._(
                    "Only one global pivot date record is allowed. "
                    "Edit the existing one instead of creating a new one."
                )
            )
        return super().create(vals_list)

    @api.model
    def _get_singleton(self):
        record = self.search([], limit=1)
        if not record:
            record = self.create({})
        return record
```

Create `mis_builder_global_pivot_date/security/ir.model.access.csv`:

```
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_mis_report_global_date_manager,access_mis_report_global_date_manager,model_mis_report_global_date,account.group_account_manager,1,1,1,1
access_mis_report_global_date_user,access_mis_report_global_date_user,model_mis_report_global_date,base.group_user,1,0,0,0
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -i mis_builder_global_pivot_date`
Expected: PASS (3 tests: `test_get_singleton_creates_one_if_missing`, `test_get_singleton_returns_existing_record`, `test_create_second_record_raises`)

- [ ] **Step 5: Commit**

```bash
git add mis_builder_global_pivot_date/__init__.py mis_builder_global_pivot_date/__manifest__.py mis_builder_global_pivot_date/models mis_builder_global_pivot_date/security mis_builder_global_pivot_date/tests
git commit -m "feat(mis_builder_global_pivot_date): add global pivot date singleton model"
```

---

### Task 2: Monthly reset cron and initial data record

**Files:**
- Modify: `mis_builder_global_pivot_date/models/mis_report_global_date.py`
- Create: `mis_builder_global_pivot_date/data/mis_report_global_date_data.xml`
- Create: `mis_builder_global_pivot_date/data/ir_cron.xml`
- Modify: `mis_builder_global_pivot_date/__manifest__.py`
- Test: `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py`

**Interfaces:**
- Consumes: `MisReportGlobalDate._get_singleton()` from Task 1.
- Produces: `MisReportGlobalDate._cron_reset_to_first_of_month(self)` (no args beyond `self`, no return value), called by the `ir.cron` record `mis_builder_global_pivot_date.ir_cron_reset_global_pivot_date`.

- [ ] **Step 1: Write the failing test**

Add to `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py` (inside the existing test class):

```python
    def test_cron_resets_to_first_of_month(self):
        singleton = self.global_date_model._get_singleton()
        singleton.date = "2020-01-15"
        self.global_date_model._cron_reset_to_first_of_month()
        expected = fields.Date.context_today(singleton).replace(day=1)
        self.assertEqual(singleton.date, expected)
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -u mis_builder_global_pivot_date`
Expected: FAIL with `AttributeError: 'mis.report.global.date' object has no attribute '_cron_reset_to_first_of_month'`

- [ ] **Step 3: Implement the cron method**

In `mis_builder_global_pivot_date/models/mis_report_global_date.py`, add this method to the `MisReportGlobalDate` class (after `_get_singleton`):

```python
    @api.model
    def _cron_reset_to_first_of_month(self):
        singleton = self._get_singleton()
        singleton.date = fields.Date.context_today(self).replace(day=1)
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -u mis_builder_global_pivot_date`
Expected: PASS (4 tests total)

- [ ] **Step 5: Add the initial data record and the cron XML**

Create `mis_builder_global_pivot_date/data/mis_report_global_date_data.xml`:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<odoo noupdate="1">
    <record id="mis_report_global_date_default" model="mis.report.global.date">
        <field name="date" eval="(DateTime.today().replace(day=1)).strftime('%Y-%m-%d')" />
    </record>
</odoo>
```

Create `mis_builder_global_pivot_date/data/ir_cron.xml`:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<odoo noupdate="1">
    <record id="ir_cron_reset_global_pivot_date" model="ir.cron">
        <field name="name">Reset MIS Builder global pivot date to 1st of month</field>
        <field name="model_id" ref="model_mis_report_global_date" />
        <field name="code">model._cron_reset_to_first_of_month()</field>
        <field name="interval_number">1</field>
        <field name="interval_type">months</field>
        <field
            name="nextcall"
            eval="(DateTime.today().replace(day=1) + relativedelta(months=1, hour=0, minute=30, second=0)).strftime('%Y-%m-%d %H:%M:%S')"
        />
        <field name="active" eval="True" />
    </record>
</odoo>
```

Update `mis_builder_global_pivot_date/__manifest__.py` `data` list to:

```python
    "data": [
        "security/ir.model.access.csv",
        "data/mis_report_global_date_data.xml",
        "data/ir_cron.xml",
    ],
```

- [ ] **Step 6: Run the full test suite once more (data files must load cleanly)**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -u mis_builder_global_pivot_date`
Expected: PASS, module upgrades without XML errors, and `mis_report_global_date_default` exists exactly once (the `create()` guard from Task 1 means a second `noupdate` load attempt on module update will not create a duplicate — `noupdate="1"` records are only created once, on first install).

- [ ] **Step 7: Commit**

```bash
git add mis_builder_global_pivot_date/models/mis_report_global_date.py mis_builder_global_pivot_date/data mis_builder_global_pivot_date/__manifest__.py mis_builder_global_pivot_date/tests/test_mis_report_global_date.py
git commit -m "feat(mis_builder_global_pivot_date): add monthly reset cron and initial singleton data"
```

---

### Task 3: Wire `mis.report.instance` to the global pivot date

**Files:**
- Create: `mis_builder_global_pivot_date/models/mis_report_instance.py`
- Modify: `mis_builder_global_pivot_date/models/__init__.py`
- Modify: `mis_builder_global_pivot_date/__init__.py`
- Modify: `mis_builder_global_pivot_date/__manifest__.py`
- Test: `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py`

**Interfaces:**
- Consumes: `MisReportGlobalDate._get_singleton()` from Task 1.
- Produces: `mis.report.instance.global_date_id` (Many2one to `mis.report.global.date`, required); overridden `_compute_pivot_date` on `mis.report.instance` (same method name as core, new `@api.depends("global_date_id.date")`); module-level `_post_init_hook(env)` function in the root `__init__.py`, referenced from `__manifest__.py`'s `post_init_hook` key. Consumed by Task 4 (views) and by anyone reading `instance.pivot_date`.

- [ ] **Step 1: Write the failing tests**

Add to `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py`. First, extend `setUp` to create a `mis.report` template (needed to create `mis.report.instance` records), replacing the existing `setUp` body:

```python
class TestMisReportGlobalDate(common.TransactionCase):
    def setUp(self):
        super().setUp()
        self.global_date_model = self.env["mis.report.global.date"]
        self.report = self.env["mis.report"].create({"name": "test report"})

    def _create_instance(self, **extra_vals):
        vals = {
            "name": "test instance",
            "report_id": self.report.id,
            "comparison_mode": False,
        }
        vals.update(extra_vals)
        return self.env["mis.report.instance"].create(vals)
```

Then add these test methods to the class:

```python
    def test_new_instance_is_linked_to_singleton(self):
        singleton = self.global_date_model._get_singleton()
        instance = self._create_instance()
        self.assertEqual(instance.global_date_id, singleton)

    def test_instance_pivot_date_follows_global_date(self):
        singleton = self.global_date_model._get_singleton()
        singleton.date = "2026-03-01"
        instance = self._create_instance()
        self.assertEqual(instance.pivot_date, fields.Date.from_string("2026-03-01"))

    def test_changing_global_date_updates_all_instances(self):
        self.global_date_model._get_singleton()
        instance_1 = self._create_instance(name="instance 1")
        instance_2 = self._create_instance(name="instance 2")
        instance_1.global_date_id.date = "2026-07-01"
        self.assertEqual(instance_1.pivot_date, fields.Date.from_string("2026-07-01"))
        self.assertEqual(instance_2.pivot_date, fields.Date.from_string("2026-07-01"))

    def test_context_pivot_date_still_takes_priority(self):
        singleton = self.global_date_model._get_singleton()
        singleton.date = "2026-07-01"
        instance = self.env["mis.report.instance"].with_context(
            mis_pivot_date="2026-01-15"
        ).create(
            {
                "name": "instance with context override",
                "report_id": self.report.id,
                "comparison_mode": False,
            }
        )
        self.assertEqual(instance.pivot_date, fields.Date.from_string("2026-01-15"))

    def test_post_init_hook_backfills_existing_instances(self):
        instance = self._create_instance()
        instance.global_date_id = False
        from odoo.addons.mis_builder_global_pivot_date import _post_init_hook

        _post_init_hook(self.env)
        singleton = self.global_date_model._get_singleton()
        self.assertEqual(instance.global_date_id, singleton)
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -u mis_builder_global_pivot_date`
Expected: FAIL — `global_date_id` field does not exist on `mis.report.instance`, and `_post_init_hook` is not importable.

- [ ] **Step 3: Implement the `mis.report.instance` extension**

Create `mis_builder_global_pivot_date/models/mis_report_instance.py`:

```python
# License AGPL-3.0 or later (https://www.gnu.org/licenses/agpl.html).

from odoo import api, fields, models


class MisReportInstance(models.Model):
    _inherit = "mis.report.instance"

    global_date_id = fields.Many2one(
        comodel_name="mis.report.global.date",
        string="Global pivot date",
        required=True,
        default=lambda self: self.env["mis.report.global.date"]._get_singleton().id,
    )

    @api.depends("global_date_id.date")
    def _compute_pivot_date(self):
        for record in self:
            if self.env.context.get("mis_pivot_date"):
                record.pivot_date = self.env.context.get("mis_pivot_date")
            elif record.global_date_id:
                record.pivot_date = record.global_date_id.date
            else:
                record.pivot_date = fields.Date.context_today(record)
```

Update `mis_builder_global_pivot_date/models/__init__.py`:

```python
from . import mis_report_global_date
from . import mis_report_instance
```

Update `mis_builder_global_pivot_date/__init__.py`:

```python
from . import models


def _post_init_hook(env):
    global_date = env["mis.report.global.date"]._get_singleton()
    instances = env["mis.report.instance"].search([("global_date_id", "=", False)])
    if instances:
        instances.write({"global_date_id": global_date.id})
```

Update `mis_builder_global_pivot_date/__manifest__.py` to add the hook (add this key next to `"data"`):

```python
    "post_init_hook": "_post_init_hook",
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -u mis_builder_global_pivot_date`
Expected: PASS (9 tests total)

- [ ] **Step 5: Commit**

```bash
git add mis_builder_global_pivot_date/models mis_builder_global_pivot_date/__init__.py mis_builder_global_pivot_date/__manifest__.py mis_builder_global_pivot_date/tests/test_mis_report_global_date.py
git commit -m "feat(mis_builder_global_pivot_date): centralize mis.report.instance pivot_date on the global singleton"
```

---

### Task 4: Views — singleton screen, menu, and hiding the old per-instance date field

**Files:**
- Create: `mis_builder_global_pivot_date/views/mis_report_global_date_views.xml`
- Create: `mis_builder_global_pivot_date/views/mis_report_instance_views.xml`
- Modify: `mis_builder_global_pivot_date/__manifest__.py`
- Test: `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py`

**Interfaces:**
- Consumes: `mis.report.global.date` model (Task 1), `mis_builder.mis_report_conf_menu` menu id (core `mis_builder/views/mis_report.xml:304`), `mis_builder.mis_report_instance_view_form` view id (core `mis_builder/views/mis_report_instance.xml:54`).
- Produces: XML ids `mis_report_global_date_view_form`, `mis_report_global_date_open_action`, `mis_report_global_date_menu`, `mis_report_instance_view_form_hide_date` — not consumed by later tasks, this is the final user-facing wiring.

- [ ] **Step 1: Write the failing test**

Add to `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py`:

```python
    def test_menu_and_action_are_registered(self):
        action = self.env.ref(
            "mis_builder_global_pivot_date.mis_report_global_date_open_action"
        )
        self.assertEqual(action.model_id.model, "mis.report.global.date")
        menu = self.env.ref("mis_builder_global_pivot_date.mis_report_global_date_menu")
        self.assertEqual(menu.action.id, action.id)

    def test_open_action_returns_singleton_form(self):
        action_record = self.env.ref(
            "mis_builder_global_pivot_date.mis_report_global_date_open_action"
        )
        result = action_record.run()
        singleton = self.global_date_model._get_singleton()
        self.assertEqual(result["res_model"], "mis.report.global.date")
        self.assertEqual(result["res_id"], singleton.id)

    def test_report_instance_form_hides_date_field(self):
        view = self.env.ref("mis_builder.mis_report_instance_view_form")
        rendered = self.env["mis.report.instance"].fields_view_get(
            view_id=view.id, view_type="form"
        )
        self.assertIn('"invisible": true', rendered["arch"].replace("'", '"'))
```

Note: the last assertion is a light smoke check (the inherited view loaded and applied an `invisible` attribute somewhere); the important, precise check is `test_menu_and_action_are_registered` and `test_open_action_returns_singleton_form`.

- [ ] **Step 2: Run tests to verify they fail**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -u mis_builder_global_pivot_date`
Expected: FAIL — `ValueError: External ID not found` for the action/menu refs.

- [ ] **Step 3: Add the views**

Create `mis_builder_global_pivot_date/views/mis_report_global_date_views.xml`:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<odoo>
    <record model="ir.ui.view" id="mis_report_global_date_view_form">
        <field name="name">mis.report.global.date.view.form</field>
        <field name="model">mis.report.global.date</field>
        <field name="arch" type="xml">
            <form string="Global Pivot Date" create="false" delete="false">
                <sheet>
                    <group>
                        <field name="date" />
                    </group>
                </sheet>
            </form>
        </field>
    </record>

    <record model="ir.actions.server" id="mis_report_global_date_open_action">
        <field name="name">Global Pivot Date</field>
        <field name="model_id" ref="model_mis_report_global_date" />
        <field name="state">code</field>
        <field name="code">
action = {
    "type": "ir.actions.act_window",
    "res_model": "mis.report.global.date",
    "res_id": model._get_singleton().id,
    "view_mode": "form",
    "views": [(False, "form")],
    "target": "current",
}
        </field>
    </record>

    <menuitem
        id="mis_report_global_date_menu"
        parent="mis_builder.mis_report_conf_menu"
        name="Global Pivot Date"
        action="mis_report_global_date_open_action"
        sequence="19"
    />
</odoo>
```

Create `mis_builder_global_pivot_date/views/mis_report_instance_views.xml`:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<odoo>
    <record model="ir.ui.view" id="mis_report_instance_view_form_hide_date">
        <field name="name">mis.report.instance.view.form.hide.date</field>
        <field name="model">mis.report.instance</field>
        <field name="inherit_id" ref="mis_builder.mis_report_instance_view_form" />
        <field name="arch" type="xml">
            <field name="date" position="attributes">
                <attribute name="invisible">1</attribute>
            </field>
        </field>
    </record>
</odoo>
```

Update `mis_builder_global_pivot_date/__manifest__.py` `data` list to:

```python
    "data": [
        "security/ir.model.access.csv",
        "data/mis_report_global_date_data.xml",
        "data/ir_cron.xml",
        "views/mis_report_global_date_views.xml",
        "views/mis_report_instance_views.xml",
    ],
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -u mis_builder_global_pivot_date`
Expected: PASS (12 tests total)

- [ ] **Step 5: Commit**

```bash
git add mis_builder_global_pivot_date/views mis_builder_global_pivot_date/__manifest__.py mis_builder_global_pivot_date/tests/test_mis_report_global_date.py
git commit -m "feat(mis_builder_global_pivot_date): add global pivot date form, menu, and hide legacy date field"
```

---

### Task 5: README and final full-module verification

**Files:**
- Create: `mis_builder_global_pivot_date/readme/DESCRIPTION.md`
- Create: `mis_builder_global_pivot_date/README.rst`

**Interfaces:**
- Consumes: nothing new.
- Produces: nothing consumed by other tasks — this is the closing documentation + verification task.

- [ ] **Step 1: Write the README**

Create `mis_builder_global_pivot_date/readme/DESCRIPTION.md`:

```markdown
Centralize the "pivot date" used by all MIS Builder report instances
behind a single, shared record.

Instead of editing the "Base date" on every `mis.report.instance` one by
one, this module adds one global pivot date record. Changing it updates
the `pivot_date` — and therefore every relative period — of all reports
at once. A monthly scheduled action resets it automatically to the 1st
day of the current month; it can still be overridden manually at any
time from Accounting > Configuration > MIS Reporting > Global Pivot Date.
```

Create `mis_builder_global_pivot_date/README.rst`:

```rst
==============================
MIS Builder Global Pivot Date
==============================

Centralize the "pivot date" used by all MIS Builder report instances
behind a single, shared record.

Instead of editing the "Base date" on every ``mis.report.instance`` one
by one, this module adds one global pivot date record. Changing it
updates the ``pivot_date`` — and therefore every relative period — of
all reports at once. A monthly scheduled action resets it automatically
to the 1st day of the current month; it can still be overridden manually
at any time from Accounting > Configuration > MIS Reporting > Global
Pivot Date.

Usage
=====

1. Go to Accounting > Configuration > MIS Reporting > Global Pivot Date.
2. Edit the single "Global pivot date" field.
3. All MIS Builder reports using relative periods recompute immediately.

The date is automatically reset to the 1st of the current month at the
start of every month.
```

- [ ] **Step 2: Run the full module test suite one last time**

Run: `python odoo-bin -d <test_db> --test-enable --test-tags mis_builder_global_pivot_date --stop-after-init -u mis_builder_global_pivot_date`
Expected: PASS (all 12 tests, no warnings about missing XML ids or broken views)

- [ ] **Step 3: Install the module fresh on a scratch database to verify `post_init_hook` and data loading end-to-end**

Run: `python odoo-bin -d <scratch_test_db> -i mis_builder,mis_builder_global_pivot_date --stop-after-init`
Expected: clean install, no traceback. Then, in an Odoo shell (`python odoo-bin shell -d <scratch_test_db>`), run:

```python
env["mis.report.global.date"].search_count([])  # expect 1
env["mis.report.instance"].search([]).mapped("global_date_id")  # expect all set, no False
```

- [ ] **Step 4: Commit**

```bash
git add mis_builder_global_pivot_date/readme mis_builder_global_pivot_date/README.rst
git commit -m "docs(mis_builder_global_pivot_date): add module readme"
```

---

## Self-Review Notes

- **Spec coverage:** singleton model ✓ (Task 1), monthly cron auto-reset to 1st of month ✓ (Task 2), `mis.report.instance` linkage + live recompute of all reports ✓ (Task 3), `mis_pivot_date` context priority preserved ✓ (Task 3, test `test_context_pivot_date_still_takes_priority`), manual override screen ✓ (Task 4), migration of pre-existing reports via `post_init_hook` ✓ (Task 3), no core `mis_builder` file touched ✓ (all files are under `mis_builder_global_pivot_date/`), security groups mirrored from core ✓ (Task 1).
- **Known, expected side effect (documented, not a bug):** once this module is installed, the core module's own `tests/test_period_dates.py`, which sets `instance.date` directly and expects `pivot_date` to follow it, would no longer hold — because `date` becomes cosmetic/hidden and `pivot_date` now comes from the global singleton. This only matters if someone runs `mis_builder`'s test suite in a database where `mis_builder_global_pivot_date` is also installed; it does not affect this module's own test suite or `mis_builder`'s CI (which does not depend on this new module).
