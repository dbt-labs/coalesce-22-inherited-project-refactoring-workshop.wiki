## 🧙 Welcome to Lesson 3!
In this lesson, you're going to learn some tips and tricks which will help you in your refactoring journey.

## 🎒 Acquired Items
✨ You've just acquired new items!
- [Codegen Package](https://hub.getdbt.com/dbt-labs/codegen/latest/)
- [Audit Helper Package](https://hub.getdbt.com/dbt-labs/audit_helper/latest/)
- [The `example/auditing` branch](example/auditing)
- [The fully refactored DAG plan](https://whimsical.com/fully-refactored-project-coalesce-2022-inherited-project-refacto-WnRLHwFNCQrAjG2fXyQsam)

## 📘 Walkthrough
| :warning: We'll now be working within the project rather than just viewing it. The exercises will require the ability to run and compile models and preview results, so if you're using dbt Core you will also need to have your warehouse's query workspace open. Be sure to follow the instructions for your set up (dbt Cloud or dbt Core). If you missed any setup steps, start back at the [README](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/blob/main/README.md) |
|---|

### Unit 1: Generating Models
Creating a bunch of staging models can be tedious! Thankfully, there's a package that helps with that - [codegen](https://hub.getdbt.com/dbt-labs/codegen/latest/)!

- [ ] Navigate to the project to get prepared for developing.
- [ ] Create a new branch with this convention `<first initial + last name>/codegen_exercise`   
  Example: `cberger/codegen_exercise`
- [ ] Run `dbt deps` to install the packages that are included. The package we'll be using is `codegen`.
- [ ] Create a new folder within the `/models` folder called `staging`.
- [ ] Create a new folder in `/staging` called `tpch`.
- [ ] Create a new file called `stg_tpch__suppliers.sql`.

&nbsp;

We'll be using the [`generate_base_model` macro](https://github.com/dbt-labs/dbt-codegen/tree/0.8.0/#generate_base_model-source) from the package.  

- :cloud: **If using dbt Cloud**
  - [ ] Open up a new scratchpad in the IDE with the ➕ in the upper right-hand corner.
  - [ ] Copy and paste this snippet, which is copied from the documentation linked above and changed to reference our `TPCH_SF1` source
      configurations:  
  ```jinja
  {{ codegen.generate_base_model(
       source_name='TPCH_SF1',
       table_name='supplier'
  ) }}
  ```
  - [ ] Hit the `Compile` button located under the text editor pane.
  - [ ] Copy the code that was generated and paste it into the new `stg_tpch__suppliers.sql` model.
  - [ ] Save your changes.

- :rock: **If using dbt Core**
  - [ ] From your command line run the following command, which has been copied from the documentation above and changed to reference our 
    `TPCH_SF1` source configurations:  
    ```bash
    $ dbt run-operation generate_base_model --args '{"source_name": "TPCH_SF1", "table_name": "supplier"}'
    ```
  - [ ] Copy the code that was generated and paste it into the new `stg_tpch__suppliers.sql` model.
  - [ ] Save and commit your changes.

| :zap: 🧙 Now try it out with the rest of the sources - it's that easy! |
|---|

---

### Unit 2: Auditing and Verification
This branch contains a refactor for the `+UK_Lowcost_Brass_Suppliers` flow. We need to ensure the data is 100% correct on a row-by-row, value-by-value basis. We could write up something ourselves, but why do that when we've got the [audit_helper](https://hub.getdbt.com/dbt-labs/audit_helper/latest/) package?

- [ ] Check out the `example/auditing` branch
- [ ] Complete Section 1 . Auditing the EUR_LOWCOST_BRASS_SUPPLIERS model


---

### Unit 3: Advanced Layering

---

### Unit 4: Full Project Refactor Example

---

&nbsp;

| 🧙 YOU'VE DONE IT 🎉 You now have the skills to start planning and driving a refactor to success. This isn't it though - ready for a challenge? |
|---|
