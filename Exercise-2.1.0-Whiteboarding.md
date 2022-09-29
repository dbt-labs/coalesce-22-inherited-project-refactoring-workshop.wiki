# Overview
|||
|-|-|
| 🐱 | Okay, we've got all these ideas. Now what? |
| 🧙 | Now we're going to take our ideas and put them on paper! This will provide a chance for our inner-selves to speak to our outer-selves about the real plan. It also gives our team the chance to visualize the idea and create meaningful conversation around it. |
| 🧙 | Here's [a template](https://whimsical.com/template-diagramming-exercise-Lpfs9DUN3E9oL4nB9GsVjz) to help you out with the following exercise! |
| 🐱 | Awwww yeah! |

# Instructions
Start implementing better practices for naming and architecture that you flagged in your notes from Lesson 1 as you work through the following exercise. These are the things that we want to keep in mind as we're building out our new DAG - some of the ideas won't be visible until we start working with the code, but we can start by laying out our ideas. The goal is to have a map for our refactor - the path we **actually** take may vary a little, but with our plan we'll be going in the same general direction with all the right stops.

- [ ] Create your first layer of models - one model for each source node.  
- [ ] Create a node which will be our ending data product. In Lesson 1 we identified this data entity represents parts and their suppliers. 
  Be sure to name it accordingly.
- [ ] Create the nodes which will consume our ending data product in order to reproduce the results necessary for stakeholders.
- [ ] If you haven't already, link up your dependencies!

<details>
  <summary> 🗒️ Example notes from Lesson 1 </summary>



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

| 🧙 | That was it for this exercise and lesson! Ready for Lesson 3? | [Warp to Lesson 3](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/3.-Tooling-and-Refinement) |
|-|-|-|