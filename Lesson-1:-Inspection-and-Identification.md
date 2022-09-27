# Lesson 1: Inspection and Identification

## :mage: Welcome to your first session!
In this lesson, we'll be inspecting the DAG and code in the project and identifying some things about the overall structure.  
This will be essential knowledge to create our roadmap!

## **:school_satchel: Starter Items**  
It's dangerous to go alone - take these!
- [The `dbt_project_evaluator` package's README](https://github.com/dbt-labs/dbt-project-evaluator/blob/main/README.md#direct-join-to-source)  
  Use this as a guide to find the monsters in that DAG. This package was created
  from Professional Services team at dbt Labs, and identifies all of the practices
  we've been able to identify which may not be ideal. Keep in mind this is a 
  just a guide! What makes an implementation good or bad depends on the scenario.
- [The `dbt Labs Style Guide`](https://github.com/dbt-labs/corp/blob/main/dbt_style_guide.md)  
  Use this as a reference for best practices. Every team will have their own for 
  different reasons - the takeaway here is that there **should be consistentcy**
  in whichever practices are used!
- [Decluttering Exercise](https://whimsical.com/decluttering-excercise-SMjRqnbuoMM2yPypsMrwzx)
  This contains the decluttering exercise we'll be performing in this section. Copy this for your own usage.


## **:orange_book: Walkthrough**  

**1. Spin up the documentation**
   - [ ] [Generate the documentation](https://docs.getdbt.com/docs/building-a-dbt-project/documentation) for the main branch  
   - [ ] Open the [DAG](https://docs.getdbt.com/docs/building-a-dbt-project/documentation#navigating-the-documentation-site) viewer using the icon in the lower right hand corner of the documentation site.
   - [ ] Inspect the DAG and code for inefficient practices at a high level:  
     | ℹ️ | The goal is to gather information on repeated practices, which will give us a broad understanding of where to start and will come in handy when we need to take on more apprentices. We don't need to know what the logic is doing at this point! |
     |----|------|
     - Keep the dbt Project Evaluator README dbt Labs style guide open as a reference.  
     - Inspect the model code and full DAG
     - Take mental or physical notes of practices which:  
       - are possible inefficiencies according to the project evaluator README
       - should be tidied up according to the style guide
  
     &nbsp;
  
     <details> 
      <summary> ✅ Example Answer (:mage: No peeking until you do the exercise!) </summary>
  
      &nbsp;

      The following is an example of the findings you may have discovered during
      your overview of the project!

      ### Findings 
      ---
      **DAG**
      - **_Direct joins from sources_**   
        Joining directly from the source makes it easier to make unintended changes of fundamental data sets.  
 
      - **_Rejoining of upstream concepts_**  
        At one point in the DAG, we have all the data we need. We could see if we can make all the selections and calculations we need at the 
        first instance of those joins, which would lessen the need for additional joins. This would help free up compute resources.

      - **_Ending nodes which jump off of sources_**  
        If we create a model to standardize our data source, we can reduce tedious maintenance overhead when the data sources change.

      - **_Repeated joins_**  
        This is typically unnecessary - creating one model which conducts the join and reusing the result set created modularization in our 
        project (making it less complicated), and can be optimized to reduce the load on our compute resources.
      
      **Folder and File Tree**
      - **_No standard naming conventions_**  
        Onboarding employees won't get any structural information from the file names or folder structure alone. It can be equally hard to use
        and gather information from while developing.

      - **_Limited organization of models within folders_**  
        The folder structure doesn't give us hints for where the transformation flows start and end, which can result in extended onboarding 
        and dev time.

      - **_No way to identify data sets consumed by stakeholders_**  
        Managing permission sets and understanding the points at which data sets should be open to the rest of the org will be time-consuming.
        It also opens more space for making human errors, such as assigning permissions to the wrong data sets or changing data sets you 
        didn't think were being used by stakeholders.

      - **_One file for all sources_**  
        As our project scales, data sources may become cumbersome to find and maintain.

      - **_No layering concepts_**  
        Without purposeful layers, our developer's work becomes harder to maintain - there isn't anything flagging whether a model's purpose 
        is to clean data, utilize a step towards the end result, or to be consumed by stakeholders.

      **Code**
      - **_No coding conventions for yml_**  
        The sources are specified in upper and lower case - as we add more sources, it can be tedious to remember how the sources are cased 
        in order to utilize them.

      - **_No separation of business logic vs. consumption logic_** 
        Solid business logic will need to be changed less frequently than logic used to create a specific report.
        We won't be able to reuse or business logic with these two things intertwined, which means we'll end up having more models, 
        duplicated work, and possibly mismatches in how the data is being transformed. It can also affect database processing, ease of
        development, and comprehension of the data ecosystem when onboarding.

      - **_No documentation or tests_**  
        We can't verify our data quality without tests, which in results in untrustworthy data.

      - **_No coding conventions for SQL_**   
        There is no structure within the model files - logic is nested within other pieces of logic (making it hard to troubleshoot) and fields 
        don't have a standard naming convention which can cause mistakes when learning about what certain pieces of data are.
  </details>

---

**2. Pick one data flow to inspect**  
   - [ ] Focus in on the `+EUR_LOWCOST_BRASS_SUPPLIERS+` flow.  
     - [ ] Type `+EUR_LOWCOST_BRASS_SUPPLIERS+` into the `--select` pane located at the bottom of the DAG viewer
     - [ ] Hit `enter` or click `Update Graph`  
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
      <summary> ✅ Example Answer (:mage: No peeking until you do the exercise!) </summary>

      &nbsp;

      The following is an example of answers to these questions. Your opinions 
      may differ, and that's okay! :heart:

      ### Questions
      - **_:question: Which underlying data sets do we need to recreate this flow?_**  
        `tpch_sf1.nation`, `tpch_sf1.region`, `tpch_sf1.part`, `tpch_sf1.partsupp`, `tpch_sf1.supplier`

      - **_:question: What is the main data entity / idea that is being modeled?_**  
        Supplier parts

      - **_:question: Which points from the dbt Project Evaluator README jump out at you?_**  
        There is a lot of the same joins happening. We could conduct a training to brush up their skills on modular coding!

      - **_`min_supply_cost`_**: 
        - **_:question: What are some ways you could accomplish how this is used in fewer models?_**  
          A window function would allow us to do this for all regions and compare costs on the same result set. Alternatively, a CTE within the model that uses it would allow us to remove this one.
        - **_:question: Is the logic in the model complex?_**  
          The model is just getting the lowest cost found per part in a specific region. This is a simple calculation that probably should be done for all regions as our needs grow. It's is not complex, so it probably doesn't need to be it's own model.
        - **_:question: Is this model used by more than one model?_**  
          No

      - **_:question: Why does the `UK_Lowcost_Brass_Suppliers` model join in `supplier` data when it is already used in it's dependency `EUR_LOWCOST_BRASS_SUPPPLIERS`?_**  
        It looks like it needed the field `availqty`, but it was not made available for one reason or another in the `EUR` model.

      - **_:question: Could we create one model which aupply enough data to create both the `EUR` and `UK` models? Why or why not?_**  
        I think so! Both `UK` and `EUR` models have a commonality; they both use the main idea supplier parts. We should be able to make this data set and then filter easily for each model based on their needs.
  </details>

---

**3. Model Code Deep Dive**
   - [ ] Inspect the code for the following models:
     - `min_supply_cost`
     - `EUR_LOWCOST_BRASS_SUPPLIERS`
     - `UK_Lowcost_Brass_Suppliers`
   - [ ] Think about your answers for the following questions:
     - :question: What types of joins are happening? 
     - :question: Do those joins allow for flexible usage of the result set?
     - :question: Which filters are being used? 
     - :question: Are the filters representative of what our org cares about, or are they reflective of a slice of what our org cares about?
   - [ ] 🧙 TIME FOR DECLUTTERING! 🪄 
     - In your copy of the [Decluttering Exercise](https://whimsical.com/decluttering-excercise-SMjRqnbuoMM2yPypsMrwzx), the logic found in
       our flow's joins and filters have been added. 
     - You have two spaces: **Solid Business Logic** and **Business Intelligence Logic**. 
     - Move the pieces of logic to their appropriate spaces.

     &nbsp;

     <details>
       <summary> ✅ Example Answer (:mage: No peeking until you do the exercise!) </summary>
     
        &nbsp;

        The following is an example of answers for the questions and exercise:

        ### Questions
        - :question: What types of joins are happening?  
        It looks like there are inner joins happening.

        - :question: Do those joins allow for flexible usage of the result set?  
          The joins limit the data set to only records found in both tables.

        - :question: Which filters are being used?  
          There are filters to match up rows and filters for locations and part sizes

        - :question: Are the filters representative of what our org cares about, or are they reflective of a slice of what our org cares about?  
          Some of the filters are things our entire organization cares about, like how pieces of data should come together. Some pieces such as
          location and part size could be changed for other reporting needs, which makes the ending products less flexible in their usage. 

        ### Decluttering Exercise  
        **Solid Business Logic**  
        - `p_partkey = ps_partkey`
        - `s_suppkey = ps_suppkey`
        - `s_nationkey = n_nationkey`
        - `n_regionkey = r_regionkey`
        - `where part supplier cost is equal to the lowest in region`  
          (Maybe?) This could be made into solid business logic, but as a flag rather than a filter.

        **Business Intelligence Logic**  
        - `p_size = 15`
        - `p_type LIKE '%BRASS'`
        - `r_name = 'EUROPE'`
        - `n_name = 'UNITED KINGDOM'`
        - `where part supplier cost is equal to the lowest in region`  
          In reference to the same entry in the business logic section, this would exist at the BI layer, but the work to get it could be made
          easier from the business logic layer.
     </details>

### :mage: You're really good at this! :triumph: 
You're ready for the next lesson. Off you go! :honeybee: