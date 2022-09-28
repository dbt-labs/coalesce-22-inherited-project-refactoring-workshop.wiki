### Overview
|||
|-|-|
| 🧙 | We haven't performed a refactor yet in this project because there are [other mages there who specialize in instruction for that subject](https://courses.getdbt.com/courses/refactoring-sql-for-modularity)! Instead, I'll be providing you with some additional knowledge for working through a refactor. |
| 🧙 | It's time to audit our newly refactored models against our old models to make sure they're 100% correct. Follow the instructions below for your preferred development style. |

### dbt Cloud Instructions
  - [ ] Check out the `example/auditing` branch.
  - [ ] From the IDE, navigate into the `_resources/auditing_code/exercise_1` folder.
  - [ ] Open the `audit_compare_relations__eu_lowcost_brass_suppliers.sql` file.
  - [ ] Hit `Preview`. 
  - [ ] Uh Oh! Looks like we've encountered some issues. Scroll to the bottom of the log output. You should see this message:  
    ```bash
    Got an exception: Database Error
    Unrecognized name: p_name; Did you mean part_name? at [92:5]
    ```
  - [ ] Figure out what the issue is. Hints:
    - The issue has something to do with these models:
      - `/models/suppliers/EUR_LOWCOST_BRASS_SUPPLIERS`
      - `/models/reports/report__eu_lowcost_brass_suppliers_size_15`
    - You can hit the `Compile` button on the auditing code to see what the underlying query of the `audit_helper` function is trying to do.
  - [ ] When you're done, scroll to the bottom of this page to see the answer if you're interested.

### dbt Core Instructions
  - [ ] Check out the `example/auditing` branch.
  - [ ] From your text editor, navigate into the `_resources/auditing_code/exercise_1` folder.
  - [ ] Move the `audit_compare_relations__eu_lowcost_brass_suppliers.sql` file to the `/analyses` folder.
  - [ ] Run `dbt compile`.
  - [ ] From the `/target/compiled/analyses` folder, open the `audit_compare_relations__eu_lowcost_brass_suppliers.sql` file.
  - [ ] Copy and paste the compiled code into your SQL runner to preview the results.
  - [ ] Uh Oh! Looks like we've an issue. Scroll to the bottom of the log output. You should see a similar message:  
    ```bash
    Unrecognized name: p_name; Did you mean part_name? at [92:5]
    ```
  - [ ] Figure out what the issue is. Hints:
    - The issue has something to do with these models:
      - `/models/suppliers/EUR_LOWCOST_BRASS_SUPPLIERS`
      - `/models/reports/report__eu_lowcost_brass_suppliers_size_15`
    - Check out the compiled code to see what the underlying query of the `audit_helper` function is trying to do.
  - [ ] When you're done, scroll to the bottom of this page to see the answer if you're interested.

&nbsp;

<details>
   <summary> ✅ What was the issue? Answer here! (🧙 No peeking until you complete this unit!) </summary>
   
   &nbsp;

   The issue occurred because the two models being compared had different column names in their result sets. This is a great topic to explore - continue on to the next exercise to see how we can resolve this!

</details>
