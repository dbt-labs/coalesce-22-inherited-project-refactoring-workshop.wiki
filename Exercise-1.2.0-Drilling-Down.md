# Overview
|||
|-|-|
| 🐱 | Okay, but I still don't know where to start! ;_; |
| 🧙 | Let's just pick a small flow of data to work with - by working in pieces we can gain better control of the situation. We'll use the same methods as before, but we may go a little deeper this time. |
| 🐱 | Let's do this then! I'm ready 😤 |
| 🧙 | Hey, don't forget your [dbt Project Evaluator README](https://github.com/dbt-labs/dbt-project-evaluator/blob/main/README.md#direct-join-to-source) and [dbt Labs Style Guide!](https://github.com/dbt-labs/corp/blob/main/dbt_style_guide.md) |

Now we're going to focus on one flow of data - we want to choose a small chunk of work to inspect. This will help give us ideas for how we'd like to refactor, and isn't as overwhelming as looking at the entire DAG!

# Instructions
- [ ] Focus in on the `+EUR_LOWCOST_BRASS_SUPPLIERS+` flow.  
- [ ] Type `+EUR_LOWCOST_BRASS_SUPPLIERS+` into the `--select` pane located at the bottom of the DAG viewer
      - Hit `enter` or click `Update Graph`  
- [ ] Record your answer to the following questions:
  - ❓ Which underlying data sets do we need to recreate this flow?
  - ❓ What is the main data entity/idea that is being modeled?
  - ❓ Which points from the dbt Project Evaluator README jump out at you?
  - Inspect the `min_supply_cost` model:
    - ❓ What are some ways you could accomplish how this is used in fewer models?
    - ❓ Is the logic in the model complex? Does it warrant being a separate model?
    - ❓ Is this model used by more than one model?
  - ❓ Why does the `UK_Lowcost_Brass_Suppliers` model join in `supplier` data when it is already used in its dependency
       `EUR_LOWCOST_BRASS_SUPPPLIERS`?
  - ❓ Could we create one model to supply enough data for creating both the `EUR` and `UK` models? Why or why not?
    
&nbsp;
     
<details>
  <summary> ✅ Example Answers (🧙 No peeking until you finish the unit!) </summary>

  &nbsp;

  | Question Set: |
  |---------------|

  - **_:question: Which underlying data sets do we need to recreate this flow?_**  
    `tpch_sf1.nation`, `tpch_sf1.region`, `tpch_sf1.part`, `tpch_sf1.partsupp`, `tpch_sf1.supplier`

  - **_:question: What is the main data entity/idea that is being modeled?_**  
    Supplier parts

  - **_:question: Which points from the dbt Project Evaluator README jump out at you?_**  
    There are a lot of the same joins happening. We could conduct training to brush up their skills on modular coding!

  - **_`min_supply_cost`_**: 
    - **_:question: What are some ways you could accomplish how this is used in fewer models?_**  
      A window function would allow us to do this for all regions and compare costs on the same result set. Alternatively, a CTE within the 
      model that uses it would allow us to remove this one.

    - **_:question: Is the logic in the model complex?_**  
      The model is just getting the lowest cost found per part in a specific region. This is a simple calculation that probably should be done 
      for all regions as our needs grow. It's not complex, so it probably doesn't need to be its own model.

    - **_:question: Is this model used by more than one model?_**  
      No

  - **_:question: Why does the `UK_Lowcost_Brass_Suppliers` model join in `supplier` data when it is already used in its dependency 
    `EUR_LOWCOST_BRASS_SUPPLIERS`?_**  
    It looks like it needed the field `availqty`, but it was not made available for one reason or another in the `EUR` model.

  - **_:question: Could we create one model to supply enough data for creating both the `EUR` and `UK` models? Why or why not?_**  
    I think so! Both `UK` and `EUR` models have a commonality; they both use the main idea of supplier parts. We should be able to make this 
    data set and then filter easily for each model based on their needs.
</details>

| 🧙 | That was it for this exercise! Ready for Lesson 1 Unit 3? | [Warp to Unit 3](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/1.-Inspection-and-Identification#unit-3-model-usage-deep-dive) |
|-|-|-|