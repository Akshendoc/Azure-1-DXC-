# 💾 Azure SQL Database Provisioning and Table Setup

### Key Steps Summary:

The entire provisioning and setup process for the destination database can be broken down into these three main steps:

1.  **Create Azure SQL resource:** Provisioning the server and database with specific networking and development settings.
2.  **Connect to Azure SQL resource:** Accessing the database using the Azure Portal's built-in Query editor.
3.  **Create SQL table:** Executing a `CREATE TABLE` query to define the `data.full_wait_times` destination table.

---

## 1. ☁️ Create Azure SQL Resource

The goal is to provision an Azure SQL Database with specific configurations for a development environment.

1.  **Search & Select:** In the Azure search bar, search for `SQL` and select the **SQL databases** service.
2.  Select the **Create** button.

### Basics Tab Specifications

| Field | Setting | Notes |
| :--- | :--- | :--- |
| **Resource group** | Select the default Resource Group that appears. | |
| **Database name** | Enter a unique name (e.g., `data`). | |
| **Server** | Select **Create new**. | If you already have one, skip this sub-step. |
| **Server name** | Enter a unique name (e.g., `metrocityhealthXXX`). | Must not be in use globally. |
| **Location** | Change to **(US) East US**. | |
| **Authentication** | Select **Use SQL Authentication**. | ***Important:*** Record the **Server admin login** and **password**. |
| **Want to use SQL elastic pool** | Select **No**. | |
| **Workload environment** | Select **Development**. | Optimization for cost and performance. |
| **Compute + storage** | Select **General Purpose - Serverless**. | Default option is correct for this task. |
| **Backup storage redundancy** | Select **Geo-redundant backup storage**. | |
3.  Select **Next: Networking**.

---

### Networking Tab Specifications

| Field | Setting | Notes |
| :--- | :--- | :--- |
| **Connectivity method** | Set to **Public endpoint**. | |
| **Allow Azure services and resources to access this server** (Firewall rules) | Set to **Yes**. | Allows Azure Data Factory to connect. |
| **Add current client IP address** (Firewall rules) | Set to **Yes**. | Allows your current computer to connect for setup/testing. |
| **Connection policy / TLS version** | Leave as **Default** / **TLS 1.2**. | |
4.  Select **Review + create**.
5.  Select **Create** to provision the service. Wait for the deployment to complete.

---

## 2. 🔌 Connect to Azure SQL Resource

Once the resource is provisioned, you need to connect to execute the table creation script.

1.  Navigate back to the **SQL databases** service list and select the database you provisioned (e.g., `data`).
2.  From the left-hand navigation menu, select **Query editor (preview)**.
3.  When prompted, enter the **SQL password** that you created in Step 1 for the Server admin login.
4.  Select **OK** to connect to the database.

---

## 3. 📝 Create SQL Table

You will now create the destination table where the clean, combined data will reside.

1.  **Create Schema:** In the Query editor, execute the following command to create the schema (grouping) for the table:
    ```sql
    CREATE SCHEMA data;
    ```
2.  **Create Table:** Copy and paste the table creation query into the editor and click the **Run** button to execute it. This creates the table `data.full_wait_times`.

    ```sql
    CREATE TABLE data.full_wait_times (
        hospital_id INT,
        patient_id INT,
        procedure_id INT,
        wait_time INT, 
        hospital_name VARCHAR(100),
        hospital_leader_name VARCHAR(100)
    );
    ```
3.  **Verify Table:** Execute a simple query to confirm the table exists and verify its schema:
    ```sql
    SELECT * FROM data.full_wait_times;
    ```
