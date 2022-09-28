- [ ] Inspect the code for the following models:
  - `min_supply_cost`
  - `EUR_LOWCOST_BRASS_SUPPLIERS`
  - `UK_Lowcost_Brass_Suppliers`
- [ ] Think about your answers for the following questions:
  - ❓ What types of joins are happening? 
  - ❓ Do those joins allow for flexible usage of the result set?
  - ❓ Which filters are being used? 
  - ❓ Are the filters representative of what our org cares about, or are they reflective of a slice of what our org cares about?

🧙 TIME FOR DECLUTTERING! 🪄 
In your copy of the decluttering exercise, the logic found in our flow's joins and filters have been added. You have two spaces: **Solid Business Logic** and **Business Intelligence Logic**. Move the pieces of logic to their appropriate spaces.

- [ ] If you haven't already, copy the [decluttering exercise](https://whimsical.com/template-decluttering-exercise-DsL7x9VgdNgLKi5ujBtVM4)
- [ ] Move each piece of logic to the areas you think they fit most.

&nbsp;

<details>
  <summary> ✅ Example Answers (🧙 No peeking until you finish the unit!) </summary>
     
  &nbsp;

  Example answers for the questions in this unit:

  - ❓ What types of joins are happening?  
    It looks like there are inner joins happening.

  - ❓ Do those joins allow for flexible usage of the result set?  
    The joins limit the data set to only records found in both tables.

  - ❓ Which filters are being used?  
    There are filters to match up rows and filters for locations and part sizes

  - ❓ Are the filters representative of what our org cares about, or are they reflective of a slice of what our org cares about?  
    Some of the filters are things our entire organization cares about, like how pieces of data should come together. Some pieces such as 
    location and part size could be changed for other reporting needs, which makes the ending products less flexible in their usage. 

  Example answers for the decluttering exercise found in this unit:  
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
     This would exist at the BI layer, but the work to get a flag on cost could be made easier from the business logic side.
</details>