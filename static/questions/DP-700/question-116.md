---
question: |
    You have a Fabric lakehouse that contains the resources shown in the following table.

    | Name | Type | Description |
    | :--- | :--- | :--- |
    | Customers | Table | Stores customer details |
    | Data | Folder | Contains a file named Customers.parquet |
    | Reports | Folder | Contains a Microsoft Power BI report named Customer Analysis.pbix |
    | USCustomers | Table | Stores the details of customers located in the United States |


    You need to use a notebook to query for customers in the United States and load the filtered data into USCustomers. The solution must minimize the number of scripts used.
    
    Which statement should you use?
---
- [ ] customers.write.format("parquet").mode("append").saveAsTable("USCustomers")
- [ ] customers.write.format("delta").mode("overwrite").save("Tables/USCustomers")
- [x] customers.write.format("delta").mode("overwrite").saveAsTable("USCustomers")
- [ ] customers.write. format("parquet").mode("append").save("Tables/USCustomers")
