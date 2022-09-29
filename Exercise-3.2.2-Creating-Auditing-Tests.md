# Overview
|||
|-|-|
| 🐱 | I've been using `audit_helper` a lot to help me keep track of how my changes are affecting the original data set! |
| 🧙 | That's great to hear! How are you liking it? |
| 🐱 | I love it! I have to admit, it can be tiring sometimes flipping back and forth from coding to auditing, though. |
| 🧙 | That's perfect for our final lesson! This will require you to combine two of your existing skill sets: creating tests and using packages. The combination creates a mighty automation that will help you make short work of that awful DAG. |
| 🐱 | 👀 I'm ready to learn! |


# Instructions
This method for automating audit validations will use a combination of [singular tests](https://docs.getdbt.com/docs/building-a-dbt-project/tests#singular-tests) and a macro from the [`audit_helper` package](https://hub.getdbt.com/dbt-labs/audit_helper/latest/).

- [ ] Navigate to the `/_resources/auditing_code/exercise_4/` folder.
- [ ] Move the files contained within into the `/tests` folder.  
  **dbt Cloud Instructions**:  
  - Click the three dots next to the file name and select `Rename`
  - Replace the path before the file name with `tests/`  
    Example: `tests/audit_tests__eu_lowcost_brass_suppliers.sql`
- [ ] Examine the file contents. These files contain the same `audit_helper` macros we were using in Exercise 1. There is one addition to this 
  - an argument `summarize` which is set to false.
   
The `summarize` argument lets you flip back and forth between a summary view like we've seen so far to a detailed comparison that shows 
mismatching rows from each table. The detailed view stacks records based on the primary key given so that it's easy to compare the same unique record found in both result sets, which makes it easy to see their differences in column values.

Tests have simple rules:  
- If no rows are returned, a test passes. 
- If rows are returned, a test fails. 

This allows you to write custom tests by returning results that you **don't** want to see. By switching our audit mode to `summarize`, we can retrieve our audit results as rows. When rows are returned, it means we have a mismatch in unique record data values. If we don't have any returned, then we're 100% validated.

Because we've just added the `audit_helper` snippets as tests, we can now run our model and audit at the same time or independently.

- [ ] To run the models and check validation at the same time, execute `dbt build -s reports suppliers`.
  You may have noticed our command changed:  
  - `reports` and `suppliers` runs and tests all models in those folders. We could also could have specified `+reports +suppliers` to run all 
    of our dependencies of those models if we changed anything upstream.
  - `build` for our purposes will first run a model, then test it, in that order (read [the docs](https://docs.getdbt.com/reference/commands/build) to learn about more things it does!). It saves us a bit of time running commands!
  
  **Note**:  
  - If you're getting an error on the `audit_tests__eu_lowcost_brass_suppliers` test, be sure that you've completed the previous lesson! This 
    builds off of our changes to the `report__eu_lowcost_brass_suppliers_size_15` model.

| 🧙 | That was it for this exercise! Ready to wrap up with Lesson 3 Units 3 and 4? | [Warp back to Lesson 3](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/3.-Tooling-and-Refinement#unit-3-advanced-layering) |
|-|-|-|