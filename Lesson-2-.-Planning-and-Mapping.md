## 🧙 Welcome to Lesson 2!
In this lesson, we'll be taking our finding from [Lesson 1](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/Lesson-1-.-Inspection-and-Identification) to map out our refactoring plan.

## 🎒 Acquired Items
✨ You've just acquired a new item!
- [Diagramming Exercise](https://whimsical.com/template-diagramming-exercise-Lpfs9DUN3E9oL4nB9GsVjz)  
  This is the diagram template we'll be using in this lesson. Copy it for your own usage.  
  
  In case you can't use Whimsical:   
  There are other tools listed [here](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/blob/main/_resources/diagramming_resources.md) which we've created templates for, as well as some other options (although you'll have to recreate the diagram yourself!)

## 📗 Walkthrough
We're going to hop in to diagramming to get the juices flowing! Use the diagram provided from above to create a new ideal DAG, keeping the best practices and findings from Lesson 1 in mind. This walkthrough will provide general steps according to best practices, but feel free to go crazy on other ideas!
  
- Working with diagrams:
  - We'll refer to the shapes on the graph as "nodes".
  - Use the line tool to represent dependencies on the graph.
  - Use green to represent data sources.
  - Use blue to represent models are built directly from a source node (this is our "standardization" layer)
  - Use orange to signify a model that will be surfaced to consumers (this is our "data product")
  - (Optional) Use yellow to signify any models building up to the data product, but happen after the first layer
  - (Optional) Use grey to represent the reports which consume the data products.

### Unit 1: Whiteboarding
- Start implementing better practices for naming and architecture that you may have flagged in your notes from Lesson 1 as you work through 
  the following:
  - [ ] Create your first layer of models - one model for each source node.  
  - [ ] Create a node which will be our ending data product. In Lesson 1 we identified this data entity represents parts and their suppliers. 
    Be sure to name it accordingly.
  - [ ] Create the nodes which will consume our ending data product in order to reproduce the results necessary for stakeholders.
  - [ ] If you haven't already, link up your dependencies!

<details>
  <summary> 🗒️ Example notes from Lesson 1 </summary>

  These are the things that we want to keep in mind as we're building out our new DAG. Some of these ideas won't be visible until we get our 
  hands in the code, but we can start by laying out our ideas. The goal is to have a map for our refactor - even though the path we actually 
  take may vary a little, we'll be going in the same general direction with all the right stops.

  | Lesson 1 Note Summary ||
  |---------------------|-------|
  | Model Names | All lower-cased
  | | Follow this convention `<model type>_<source>__<entity/table>` (omit `<source>` in marts) |
  | | Plural
  | | We'll use the model types `stg_` to signify data cleaning, `dim_`, `fct_` to signify data products ready for analytics consumption, and 
`report_` to signify code which consumes our data products for a specific result. |
  | Architecture | A single data source leads into a single model - this will be our layer for centralizing dataset-specific transformations |
  | | Models outside of the above item should not select from sources |
  | | There are joins being repeated - modularize these |
  | | There are datasets which shouldn't have to be rejoined - see if we can create a more flexible data set by adding fields vs. rejoining to get fields that were left out of a data set |

</details>

<details>
  <summary> ✅ Example DAG Idea (🧙 No peeking before completing this unit!) </summary>

  You can see our refactor idea [here](https://whimsical.com/lesson-2-refactor-uk-lowcost-brass-suppliers-Uf2nNCWfkWFx2eMAPrJZy2)!


</details>


---

&nbsp;

| 🧙 How'd you do? Just kidding - I know you did great! And now you're ready for the next lesson. [See you there!](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/Lesson-2-.-Planning-and-Mapping) 🪄 |
|---|