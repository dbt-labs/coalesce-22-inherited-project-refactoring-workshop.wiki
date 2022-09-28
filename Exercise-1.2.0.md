- [ ] Focus in on the `+EUR_LOWCOST_BRASS_SUPPLIERS+` flow.  
- [ ] Type `+EUR_LOWCOST_BRASS_SUPPLIERS+` into the `--select` pane located at the bottom of the DAG viewer
      - Hit `enter` or click `Update Graph`  
- [ ] Record your answer the following questions:
  - ❓ Which underlying data sets do we need to recreate this flow?
  - ❓ What is the main data entity / idea that is being modeled?
  - ❓ Which points from the dbt Project Evaluator README jump out at you?
  - Inspect the `min_supply_cost` model:
    - ❓ What are some ways you could accomplish how this is used in fewer models?
    - ❓ Is the logic in the model complex? Does it warrant being a separate model?
    - ❓ Is this model used by more than one model?
    - ❓ Why does the `UK_Lowcost_Brass_Suppliers` model join in `supplier` data when it is already used in it's dependency
       `EUR_LOWCOST_BRASS_SUPPPLIERS`?
    - ❓ Could we create one model which aupply enough data to create both the `EUR` and `UK` models? Why or why not?
    
&nbsp;
     
<details>
  <summary> ✅ Example Answer (🧙 No peeking until you finish the unit!) </summary>

  &nbsp;

  Examples answers for the questions asked in this unit:

  - **_:question: Which underlying data sets do we need to recreate this flow?_**  
    `tpch_sf1.nation`, `tpch_sf1.region`, `tpch_sf1.part`, `tpch_sf1.partsupp`, `tpch_sf1.supplier`

  - **_:question: What is the main data entity / idea that is being modeled?_**  
    Supplier parts

  - **_:question: Which points from the dbt Project Evaluator README jump out at you?_**  
    There is a lot of the same joins happening. We could conduct a training to brush up their skills on modular coding!

  - **_`min_supply_cost`_**: 
    - **_:question: What are some ways you could accomplish how this is used in fewer models?_**  
      A window function would allow us to do this for all regions and compare costs on the same result set. Alternatively, a CTE within the 
      model that uses it would allow us to remove this one.

    - **_:question: Is the logic in the model complex?_**  
      The model is just getting the lowest cost found per part in a specific region. This is a simple calculation that probably should be done 
      for all regions as our needs grow. It's is not complex, so it probably doesn't need to be it's own model.

    - **_:question: Is this model used by more than one model?_**  
      No

  - **_:question: Why does the `UK_Lowcost_Brass_Suppliers` model join in `supplier` data when it is already used in it's dependency 
    `EUR_LOWCOST_BRASS_SUPPPLIERS`?_**  
    It looks like it needed the field `availqty`, but it was not made available for one reason or another in the `EUR` model.

  - **_:question: Could we create one model which aupply enough data to create both the `EUR` and `UK` models? Why or why not?_**  
    I think so! Both `UK` and `EUR` models have a commonality; they both use the main idea supplier parts. We should be able to make this 
    data set and then filter easily for each model based on their needs.
</details>