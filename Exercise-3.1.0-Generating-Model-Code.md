# Overview
|||
|-|-|
|🐱 | I'm tired of creating staging models! |
|🧙 |You can just use the [`codegen` package](https://hub.getdbt.com/dbt-labs/codegen/latest/)!|
|🐱 | WHAT 👀|
|🧙 | Yep. I'll show you using the [`generate_base_model` macro](https://github.com/dbt-labs/dbt-codegen/tree/0.8.0/#generate_base_model-source). Follow the instructions below for your preferred development style to learn how! |

Creating a bunch of staging models can be tedious! Thankfully, there's a package that helps with that - [codegen](https://hub.getdbt.com/dbt-labs/codegen/latest/)!

# dbt Cloud Instructions
  - [ ] Navigate to your project in dbt Cloud and click the `Develop` tab.
  - [ ] Create a new branch with this convention `<first initial + last name>/codegen_exercise`   
    Example: `cberger/codegen_exercise`
  - [ ] Run `dbt deps` to install the packages that are included. The package we'll be using is `codegen`.
  - [ ] Create a new folder within the `/models` folder called `staging`.
  - [ ] Create a new folder in `/staging` called `tpch`.
  - [ ] Create a new file called `stg_tpch__suppliers.sql`.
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
  - [ ] 🧙 Now try it out with the rest of the sources for some extra credit - it's that easy!

# dbt Core Instructions
  - [ ] Navigate to the project via the command line and open it within your text editor.
  - [ ] From command line, create a new branch with this convention `<first initial + last name>/codegen_exercise`   
    Example: `cberger/codegen_exercise`
  - [ ] Run `dbt deps` to install the packages that are included. The package we'll be using is `codegen`.
  - [ ] Create a new folder within the `/models` folder called `staging`.
  - [ ] Create a new folder in `/staging` called `tpch`.
  - [ ] Create a new file called `stg_tpch__suppliers.sql`.
  - [ ] From your command line run the following command, which has been copied from the documentation above and changed to reference our 
    `TPCH_SF1` source configurations:  
    ```bash
    $ dbt run-operation generate_base_model --args '{"source_name": "TPCH_SF1", "table_name": "supplier"}'
    ```
  - [ ] Copy the code that was generated and paste it into the new `stg_tpch__suppliers.sql` model.
  - [ ] Save and commit your changes.
  - [ ] 🧙 Now try it out with the rest of the sources for some extra credit - it's that easy!

| 🧙 | That was it for this exercise! Ready for Lesson 3 Unit 2? | [Warp to Unit 2](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/Exercise-3.2.0-Auditing-the-EUR_LOWCOST_BRASS_SUPPLIERS-model) |
|-|-|-|