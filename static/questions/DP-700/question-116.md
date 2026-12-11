---
question: "You have a Fabric lakehouse that contains the resources shown in the following table.




You need to use a notebook to query for customers in the United States and load the filtered data into USCustomers. The solution must minimize the number of scripts used.

Which statement should you use?"
---

- [ ] A. customers.write.format("parquet").mode("append").saveAsTable("USCustomers")
- [ ] B. customers.write.format("delta").mode("overwrite").save("Tables/USCustomers")
- [x] C. customers.write.format("delta").mode("overwrite").saveAsTable("USCustomers")
- [ ] D. customers.write. format("parquet").mode("append").save("Tables/USCustomers")