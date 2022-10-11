# Overview
|||
|-|-|
| 🐱 | This is such a messy project - I don't even know where to begin. |
| 🧙 | Let's take a look at the project and gather some ideas! |
| 🐱 | Hokay. ;_; |
| 🧙 | Don't worry - with my guidance, the [dbt Project Evaluator README](https://github.com/dbt-labs/dbt-project-evaluator/blob/main/README.md#direct-join-to-source), and the [dbt Labs Style Guide](https://github.com/dbt-labs/corp/blob/main/dbt_style_guide.md) we'll be able to come up with something in no time! |

We want to gain an understanding of important focal points for our refactor. In this section, we'll be giving the project a broad overview. Our findings will get us going in the right direction and come in handy when we're ready to plan additional training or revamp onboarding materials. We don't need to understand the logic completely at this point!

# Instructions
  - [ ] [Generate the documentation](https://docs.getdbt.com/docs/building-a-dbt-project/documentation) for the main branch  
  - [ ] Open the [DAG](https://docs.getdbt.com/docs/building-a-dbt-project/documentation#navigating-the-documentation-site) viewer using the 
      icon in the lower right-hand corner of the documentation site.
  - [ ] Inspect the full DAG and code for inefficient practices at a high level.
      - Keep the dbt Project Evaluator README dbt Labs style guide open as a reference.
      - You can also use [this slide](https://docs.google.com/presentation/d/1utIkBAITLGuatzWetJbs6ZU6sg1SWhsJarCcAyRcz94/edit#slide=id.g15d515f40ac_1_10) from the live workshop as a quick reference.
  - [ ] Take mental or physical notes of practices which:  
      - are possible inefficiencies according to the project evaluator README
      - should be tidied up according to the style guide
  
&nbsp;

<details> 
  <summary> ✅ Example Notes (🧙 No peeking until you finish the unit!) </summary>

  &nbsp;

  ![](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/blob/main/.github/gifs/exercise_1%20.gif)

  | DAG Notes: |
  |------------|
  - **_Direct joins from sources_**   
    Joining directly from the source makes it easier to make unintended changes to fundamental data sets.  

  - **_Rejoining of upstream concepts_**  
    At one point in the DAG, we have all the data we need. We could see if we can make all the selections and calculations we need at the 
    first instance of those joins, which would lessen the need for additional joins. This would help free up compute resources.

  - **_Ending nodes which jump off of sources_**  
    If we create a model to standardize our data source, we can reduce tedious maintenance overhead when the data sources change.

  - **_Repeated joins_**  
    This is typically unnecessary - creating one model which conducts the join and reusing the result set created modularization in our 
    project (making it less complicated), and can be optimized to reduce the load on our compute resources.
    
  | Folders and Files Organization Notes: |
  |---------------------------------------|
  - **_No standard naming conventions_**  
    Onboarding employees won't get any structural information from the file names or folder structure alone. It can be equally hard to use
    and gather information while developing.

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
    is to clean data, execute a process for creating the data product, or be consumed by stakeholders.

  | Code Notes: |
  |-------------|
  - **_No coding conventions for yml_**  
    The sources are specified in upper and lower case - as we add more sources, it can be tedious to remember how the sources are cased 
    to utilize them.

  - **_No separation of business logic vs. consumption logic_** 
    Solid business logic will need to be changed less frequently than logic used to create a specific report.
    We won't be able to reuse or business logic with these two things intertwined, which means we'll end up having more models, 
    duplicated work, and possibly mismatches in how the data is being transformed. It can also affect database processing, ease of
    development, and comprehension of the data ecosystem when onboarding.

  - **_No documentation or tests_**  
    We can't verify our data quality without tests, which results in untrustworthy data.

  - **_No coding conventions for SQL_**   
    There is no structure within the model files - logic is nested within other pieces of logic (making it hard to troubleshoot) and fields 
    don't have a standard naming convention which can cause mistakes when learning about what certain pieces of data are.
</details>

| 🧙 | That was it for this exercise! Ready for Lesson 1 Unit 2? | [Warp to Unit 2](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/1.-Inspection-and-Identification#unit-2-drilling-down) |
|-|-|-|