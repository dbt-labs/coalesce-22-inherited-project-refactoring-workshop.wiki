### Overview
In our previous exercise, we learned that `audit_helper` was encountering an issues because the two data sets we were comparing had different column names as the result. 

This is an interesting topic for refactoring:
1. **Should you change the original model to the new names in dev and then change them back?**
   You could do this, but it's tedious work!
2. **Should you change your new model's columns back to the old names?**
   This is fine, but be aware of the changes that will need to be made downstream of this when you make the switch to this data set. This decision will be based on the resulting workload and how much your stakeholders care about the names.
3. **Is there any other way?**
   There are some things you can do to make your reports match **_right now_**! If your column names don't match when you're ready to switch over, though, you'll still need to consider whether you want to use old or new names for columns going forward depending on how much extra work you have time for.

#### Method 1: Compare Queries Macro
The [`compare_queries` macro](https://github.com/dbt-labs/dbt-audit-helper/tree/0.6.0/#compare_queries-source) allows you to specify the select statements you want to use for the comparison. This is great to temporarily fix things while you're auditing!

### dbt Cloud Instructions

### dbt Core Instructions



