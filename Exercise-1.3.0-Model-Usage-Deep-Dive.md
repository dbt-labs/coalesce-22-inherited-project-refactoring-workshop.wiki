# Overview
|||
|-|-|
| 🐱 | I think I'm getting this! But I'm still wondering if my plan will work - don't we need to consider the logic? |
| 🧙 | Of course we do! Let's get a rough idea of what's going on in these models. |
| 🐱 | Nice! I'm ready to poke around to see what I'll find. 🕵️ |

Finally, we're going to dip our feet into the code and get some general ideas about how we're going to organize it.

# Instructions
- [ ] Inspect the code for the following models:
  - `min_supply_cost`
  - `EUR_LOWCOST_BRASS_SUPPLIERS`
  - `UK_Lowcost_Brass_Suppliers`
- [ ] Think about your answers to the following questions:
  - ❓ What types of joins are happening? 
  - ❓ Do those joins allow for flexible usage of the result set?
  - ❓ Which filters are being used? 
  - ❓ Are the filters representative of what our org cares about, or are they reflective of a slice of what our org cares about?

🧙 TIME FOR DECLUTTERING! 🪄 
|||
|-|-|
| 🐱 | Alright, I looked around... what exactly am I looking for? 😅 |
| 🧙 | It's always good to get a general idea of what the models are doing, but we should focus mainly on how the data sets relate and how they're being consumed. We may touch lightly on the actual transformations happening, which will better inform us of what we *can* do. |
| 🧙 | [Here's an exercise](https://whimsical.com/template-decluttering-exercise-DsL7x9VgdNgLKi5ujBtVM4) that will help you in decluttering those findings! |

- [ ] Take a look at slides 13-20 [here](https://docs.google.com/presentation/d/1utIkBAITLGuatzWetJbs6ZU6sg1SWhsJarCcAyRcz94/edit#slide=id.gff7ac4b7f4_1_206) to get familiar with core vs. analytics logic.

- [ ] If you haven't already, copy the [decluttering exercise](https://whimsical.com/template-decluttering-exercise-DsL7x9VgdNgLKi5ujBtVM4)

  In your copy of the decluttering exercise, pieces of logic for how our data relates and is consumed have been added.  
  
  You have two spaces:  
  - Core Business Logic
  - Analytics Logic  

- [ ] Move each piece of logic to the areas you think they fit most.

&nbsp;

<details>
  <summary> ✅ Example Answers (🧙 No peeking until you finish the unit!) </summary>
     
  &nbsp;

  | Question Set: |
  |---------------|

  - ❓ What types of joins are happening?  
    It looks like inner joins are used.

  - ❓ Do those joins allow for flexible usage of the result set?  
    The joins limit the data set to only records found in both tables.

  - ❓ Which filters are being used?  
    There are filters to match up rows and filters for locations and part sizes

  - ❓ Are the filters representative of what our org cares about, or are they reflective of a slice of what our org cares about?  
    Some of the filters are things our entire organization cares about, like how pieces of data should come together. Some pieces such as 
    location and part size could be changed for other reporting needs, which makes the ending products less flexible in their usage. 

  | Decluttering Exercise: |
  |------------------------|
  
  **Core Logic**  
  - `p_partkey = ps_partkey`
  - `s_suppkey = ps_suppkey`
  - `s_nationkey = n_nationkey`
  - `n_regionkey = r_regionkey`
  - `p_type LIKE '%BRASS'`
     There are probably many uses to filter to material type, and assuming there's no native field for this, 
     there will probably be a lot of regex involved. We could make this easier by categorizing these in dbt!
  - `where part supplier cost is equal to the lowest in region`  
     This could be made into core business logic, but as a flag rather than a filter so that it's easier to select.

  **Analytics Logic**  
  - `p_size = 15`
  - `r_name = 'EUROPE'`
  - `n_name = 'UNITED KINGDOM'`
  - `p_type LIKE '%BRASS'`
     Filtering to material type would exist in the business intelligence layer, but could be easier with some
     nicer categories that don't involve regex.
  - `where part supplier cost is equal to the lowest in region`  
     Filtering on this would exist in the business intelligence layer, but could be easier with a flag on the rows.
</details>

&nbsp;

|||
|-|-|
| 🐱 | I did it! |
| 🧙 | Sweet! This exercise was pretty straightforward, but there are many times when the distinction between solid core logic and more volatile analytics isn't clear. Going forward, remember this: core logic contains transformations and relations which don't change often and should be scoped with the rest of the data team. Analytics logic is more volatile and caters to a specific need for analysis at certain points in time.  |
| 🐱 | I can't wait to get these two ideas separated. It'll make it much easier for scoping out and assigning work! |


| 🧙 | That was it for this exercise and lesson! Ready for Lesson 2? | [Warp to Lesson 2](https://github.com/dbt-labs/coalesce-22-inherited-project-refactoring-workshop/wiki/2.-Planning-and-Mapping) |
|-|-|-|