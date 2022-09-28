Start implementing better practices for naming and architecture that you may have flagged in your notes from Lesson 1 as you work through the following:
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

  &nbsp;

  You can check out Christine and Lauren's idea for the refactor [here](https://whimsical.com/lesson-2-refactor-uk-lowcost-brass-suppliers-Uf2nNCWfkWFx2eMAPrJZy2)!


</details>