# Overview
|||
|-|-|
| 🐱 | I'm working through a refactor, but stakeholders have been pushing me to provide 100% proof that the new model results match the old one - which means I need a way to validate row-by-row and value-by-value. 😞 |
| 🧙 | Hey, there's a package for that! It's called [audit_helper](https://hub.getdbt.com/dbt-labs/audit_helper/latest/) |
| 🧙 | Two other mages in the country provide training for it. [Here's](https://github.com/dbt-labs/dbt-package-workshop) where you can find their workshop! |
| 🧙 | Since it looks like you've already got a general idea of how to use it, let's build up those muscles! |

This branch contains a refactor for the +UK_Lowcost_Brass_Suppliers flow. We need to ensure the data is 100% correct on a row-by-row, value-by-value basis. We could write up something ourselves, but why do that when we've got the [audit_helper](https://hub.getdbt.com/dbt-labs/audit_helper/latest/) package?

# dbt Cloud Instructions
  - [ ] Check out the `example/auditing` branch.
  - [ ] Execute a `dbt run` to ensure all models are built in the warehouse. 
  - [ ] From the IDE, navigate into the `_resources/auditing_code/exercise_1` folder.
  - [ ] Open the `audit_compare_relations__uk_lowcost_brass_suppliers.sql` file.
  - [ ] Hit `Preview`. 
  
  |||
  |-|-|
  | 🧙  | Did you get 100%? Great! Looks like the UK model matches exactly. We've verified that one! |
 
  - [ ] Open the `audit_compare_relations__eu_lowcost_brass_suppliers.sql` file.
  - [ ] Hit `Preview`. 

  |||
  |-|-|
  | 🧙  | Uh oh! Looks like we've encountered an issue. |

  - [ ] Scroll to the bottom of the log output. You should see this message:  
    ```bash
    Got an exception: Database Error
    Unrecognized name: p_name; Did you mean part_name? at [92:5]
    ```
  - [ ] Figure out what the issue is.  
    **Hints**:
    - The issue has something to do with these models:
      ```bash
      /models/suppliers/EUR_LOWCOST_BRASS_SUPPLIERS
      /models/reports/report__eu_lowcost_brass_suppliers_size_15
      ```
    - Inspect the compiled code by hitting the `Compile` button within the audit file - this will show you the underlying query the 
      `audit_helper` function is generating and trying to send to the warehouse.
  - [ ] Scroll to the bottom of this page to see if you've identified the issue correctly!

# dbt Core Instructions
  - [ ] Check out the `example/auditing` branch.
  - [ ] Execute a `dbt run` to ensure all models are built in the warehouse. 
  - [ ] From your text editor, navigate into the `_resources/auditing_code/exercise_1` folder.
  - [ ] Move the two files from the exercise folder to the `/analyses` folder.
  - [ ] Run `dbt compile`.
  - [ ] From the `/target/compiled/analyses` folder, open the `audit_compare_relations__uk_lowcost_brass_suppliers.sql` file.
  - [ ] Copy and paste the compiled code into your SQL runner to preview the results.
    
    |||
    |-|-|
    | 🧙  | Did you get 100%? Great! Looks like the UK model matches exactly. We've verified that one! |
  
  - [ ] From the `/target/compiled/analyses` folder, open the `audit_compare_relations__eu_lowcost_brass_suppliers.sql` file.
  - [ ] Copy and paste the compiled code into your SQL runner to preview the results.

    |||
    |-|-|
    | 🧙  | Uh oh! Looks like we've encountered an issue. |

  - [ ] Scroll to the bottom of the log output. You should see a similar message:  
    ```bash
    Unrecognized name: p_name; Did you mean part_name? at [92:5]
    ```
  - [ ] Figure out what the issue is.  
    **Hints**:
    - The issue has something to do with these models:  
      ```bash
      /models/suppliers/EUR_LOWCOST_BRASS_SUPPLIERS
      /models/reports/report__eu_lowcost_brass_suppliers_size_15
      ```
    - Inspect the compiled code to see what the underlying query of the `audit_helper` function is generating and trying to send to the 
      warehouse.
  - [ ] Move the `audit_compare_relations__eu_lowcost_brass_suppliers.sql` file from `analyses` back to the `exercise_1` folder.
  - [ ] Scroll to the bottom of this page to see if you've identified the issue correctly!

&nbsp;

<details>
   <summary> ✅ What was the issue? Answer here! (🧙 No peeking until you complete this unit!) </summary>
   
   &nbsp;

   The issue occurred because the two models being compared had different column names in their result sets. This is a great topic to explore - continue to the next exercise to see how we can resolve this!

</details>

| 🧙 | That was it for this exercise! Ready for Lesson 3 Section 2.1? | [Warp to Section 2.1](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/Exercise-3.2.1-Dealing-with-Renames) |
|-|-|-|
