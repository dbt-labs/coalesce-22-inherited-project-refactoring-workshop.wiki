# Overview
|||
|-|-|
| 🐱 | It wasn't fun running in to that error. |
| 🧙 | No, it wasn't! But it provides some great context on things you should consider while you're actually refactoring the code. |
| 🧙 | Let's get some training in to understand our options for dealing with this! |

In our previous exercise, we learned that `audit_helper` was encountering an issue because the two data sets we were comparing had different column names as the result. 

This is an interesting topic for refactoring:
1. **Should you change the original model to the new names in dev and then change them back?**  
   You could do this, but it's tedious work!
2. **Should you change your new model's columns back to the old names or vice versa?**  
   This is fine, but be aware of the changes that will need to be made downstream of this when you make the switch. This decision will be based on the resulting workload and how much your stakeholders care about the names.
3. **Is there any other way?**  
   There are some things you can do to make your reports match **_right now_**! If your column names don't match when you're ready to switch over, though, you'll still need to consider whether you want to use old or new names for columns going forward depending on how much extra work you have time for.

# Method 1: The Compare Queries Macro
The [`compare_queries` macro](https://github.com/dbt-labs/dbt-audit-helper/tree/0.6.0/#compare_queries-source) allows you to specify the select statements you want to use for the comparison. This is a great way to just make sure things are valid without changing your models!

## dbt Cloud Instructions
- [ ] Navigate to the `_resources/auditing_code/exercise_2` folder.
- [ ] Open the `audit_compare_queries__eu_lowcost_brass_suppliers.sql` file. This uses the `compare_queries` macro and selects all from the old data set, then renames the columns from the new data set for comparison.
- [ ] Hit the `Preview` button below the text editor pane.
- [ ] Success! You should have gotten a 100% Match. Continue on to Method 2.

## dbt Core Instructions
- [ ] Navigate to the `_resources/auditing_code/exercise_2` folder.
- [ ] Move the `audit_compare_queries__eu_lowcost_brass_suppliers.sql` file to the `analyses` folder. This uses the `compare_queries` macro and selects all from the old data set, then renames the columns from the new data set for comparison.
- [ ] Run `dbt compile`.
- [ ] Copy the code from the `/target/compiled/analyses/audit_compare_queries__eu_lowcost_brass_suppliers.sql` file.
- [ ] Run the query in your query runner.
- [ ] Success! You should have gotten a 100% Match. 
- [ ] Move the `audit_compare_relations__eu_lowcost_brass_suppliers.sql` file back to the `/_resources/audit_code/exercise_2` folder and continue on to Method 2.

# Method 2: Renaming at the Consumption Layer
We saw in the previous method that we can use `audit_helper` to temporarily help us. However, we still need to be considerate of what our overhead will be if the materialized reports don't match up 100% at the time we switch data sets. A better way to solve this is to rename at the consumption layer. This may be in your BI tool, or, if you keep reports in dbt maybe it's at the reporting layer.

## Instructions
- [ ] Navigate to the `_resources/auditing_code/exercise_3` folder. 
- [ ] Open the `report__eu_lowcost_brass_suppliers_size_15.sql` file.
- [ ] Inspect the code in the `/models/reports/report__eu_lowcost_brass_suppliers_size_15.sql` model and compare it with the file in the exercise folder.

|||
|-|-|
| 🧙 | Notice in the exercise code how an ending CTE takes care of the renaming for reporting - this is a great method which helps keep names that are useful in development separate from the names chosen for reporting reasons. This provides stability in the development workflow - as we spoke about in our previous lessons about separations that should be made between standard business logic vs. business intelligence logic, the same should happen for column naming. Nice names can be hard to work with and can change frequently based on how something is being understood in a report, which leads to more volatility. Because of this, it's best to push any non-standard naming as far as you can toward the consumption layer. |
- [ ] Replace the code in the `report__eu_lowcost_brass_suppliers_size_15` model under `/reports` with the code from the file in the 
  `/exercise_3` folder.
- [ ] Re-run your model by executing `dbt run -s report__eu_lowcost_brass_suppliers_size_15` - This is important because `audit_helper` is 
  going to run the auditing on what exists in the warehouse.  

  ℹ️ It's also equally important to run both the old and new models at the same time if your underlying data is frequently changing - running 
  them at the same time will ensure the audit is performed on the same data at the same point in time. The command looks something like this:  
  `dbt run -s +report_eu_lowcost_brass_suppliers_size_15 +EUR_LOWCOST_BRASS_SUPPLIERS`
- [ ] Try re-running the audit from [Exercise 3.2.0](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/Exercise-3.2.0-Auditing-the-EUR_LOWCOST_BRASS_SUPPLIERS-model). The model should now be validated at 100%.

|||
|-|-|
| 🧙 | Wow, look at those muscles! You sure are getting intimidating. 😅 |

| 🧙 | That was it for this exercise! Ready for Lesson 3 Section 2.2? | [Warp to Section 2.2](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/Exercise-3.2.2-Creating-Auditing-Tests) |
|-|-|-|

