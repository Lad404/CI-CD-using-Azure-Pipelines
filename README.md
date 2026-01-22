# End-to-End CI/CD Implementation using Azure DevOps  
### ASP.NET Application with SQL Server on Azure VM

---

## 1. Project Objective

The objective of this project was to **design, implement, troubleshoot, and validate a complete CI/CD pipeline using Azure DevOps** for a **.NET web application**, including **database automation**.

The pipeline was expected to:
- Automatically trigger on code changes
- Build and test a .NET application
- Execute database scripts
- Deploy the application to Azure App Service
- Update the live application without manual intervention

Due to **Azure subscription limitations**, Azure SQL PaaS services could not be created.  
As a real-world workaround, **SQL Server hosted on an Azure Virtual Machine (IaaS)** was used instead.

---

## 2. Tools & Technologies Used

- Azure DevOps Pipelines (YAML)
- Git (Azure Repos / GitHub)
- ASP.NET (.NET Framework)
- SQL Server on Azure VM (Windows)
- Azure App Service (Windows)
- WebDeploy
- PowerShell and `sqlcmd`
- Azure DevOps Secret Variables

---

## 3. Repository & Source Code Setup

### Initial State
The repository initially contained only the pipeline YAML file.  
No `.sln` or `.csproj` existed, which caused early build failures.

### Application Creation
A minimal ASP.NET web application was created to enable CI/CD execution:
- ASP.NET Web App
- Solution file (`.sln`)
- Project file (`.csproj`)

These files were committed and pushed to the repository, enabling the pipeline to:
- Restore dependencies
- Build the application
- Generate deployable artifacts

---

## 4. CI/CD Pipeline Configuration

The pipeline was defined using **YAML** and configured to trigger automatically on the `main` branch.

### Pipeline Trigger
```yaml
trigger:
- main
````

This ensures **Continuous Integration** on every code change.

---

## 5. Continuous Integration (CI)

### CI Responsibilities

The CI phase performs:

* Source code checkout
* NuGet package restoration
* Application build
* Unit test execution

### Outcome

* Build failures stop the pipeline
* Test failures prevent deployment
* Only successful builds proceed further

### CI Validation Screenshot

<img width="1905" height="1030" alt="Screenshot 2026-01-21 173515" src="https://github.com/user-attachments/assets/21e804e8-7b56-495f-ac8a-d38098c1cfe1" />


---

## 6. Database Strategy & Subscription Limitation

### Initial Plan

The initial plan was to use **Azure SQL Database (PaaS)** or **Azure MySQL** with built-in Azure DevOps tasks.

### Issue Faced

The Azure subscription did not allow:

* SQL PaaS provisioning in selected regions
* Required SKUs for database creation

### Final Decision

To overcome this limitation, **SQL Server was installed on a Windows Azure VM (IaaS)**.

This approach:

* Bypassed subscription restrictions
* Allowed full SQL control
* Reflected real enterprise fallback scenarios

---

## 7. SQL Server on Azure VM – Setup & Issues

### Configuration Steps

* Verified SQL Server services
* Enabled **Mixed Authentication Mode**
<img width="1840" height="1029" alt="Screenshot 2026-01-21 163623" src="https://github.com/user-attachments/assets/34ed17d5-9e54-4d32-9b6a-e8b32dbf4e86" />

* Created SQL login for pipeline usage
<img width="1570" height="892" alt="Screenshot 2026-01-21 163812" src="https://github.com/user-attachments/assets/b1cb8e60-4bed-462d-98ab-3eb1019b1d5b" />

* Opened port `1433` in:

  * Windows Firewall
  * Azure Network Security Group

### SSL / Encryption Issue

ODBC Driver 18 enforced encryption, causing connection failures.

### Resolution

Used `sqlcmd -C` to trust the server certificate.

```bash
sqlcmd -S <VM_PUBLIC_IP> -U pipelineuser -P ***** -C
```

---

## 8. Database Automation in the Pipeline

The pipeline executes SQL scripts that:

* Create a database (if not exists)
* Create required tables
* Insert test data
* Validate execution via SELECT

### Security Handling

Database password is stored as a **secret pipeline variable**.

Due to variable scoping issues, the secret was explicitly injected using:

<img width="1914" height="1039" alt="Screenshot 2026-01-21 170410" src="https://github.com/user-attachments/assets/0fce40a8-56ee-441c-8d7d-d210e87ad5a5" />


This ensured secure and reliable execution.


---

## 9. Continuous Deployment (CD) – Application Deployment

### Initial Deployment Issue

The build produced a **WebDeploy package**, but the initial deployment task expected a ZIP publish output.

This resulted in deployment failures.

<img width="1902" height="1027" alt="Screenshot 2026-01-21 171307" src="https://github.com/user-attachments/assets/9f359cb9-db03-4b44-a38b-de098c99f863" />


### Resolution

The deployment task was updated to use **WebDeploy**, which is compatible with:

* ASP.NET (.NET Framework)
* IIS-based Azure App Service

### Deployment Success Screenshot

<img width="1908" height="1039" alt="Screenshot 2026-01-21 173552" src="https://github.com/user-attachments/assets/aa5201f6-64a3-4e21-9e8f-8ea753442703" />


---

## 10. Azure App Service Configuration

* App Service Name: `DevOps-Test-App`
* OS: Windows
* Runtime: .NET Framework

<img width="1867" height="767" alt="image" src="https://github.com/user-attachments/assets/37d427ac-ed89-4215-a762-c725e80bcdae" />

<img width="1910" height="1032" alt="Screenshot 2026-01-21 173922" src="https://github.com/user-attachments/assets/9fc3c4a4-de31-401d-952b-a11b1b2e05af" />


## 11. CI/CD Validation via UI Change (Proof)

To validate **end-to-end CI/CD**, a visible UI change was made.

### Change Performed

The home page was modified to display:

```html
<h1>CI/CD Test Successful 🚀</h1>
<p>Deployed automatically via Azure DevOps pipeline</p>
<p>Deployment Time: @DateTime.Now</p>
```
<img width="1273" height="1025" alt="Screenshot 2026-01-21 174545" src="https://github.com/user-attachments/assets/be410f5d-cb97-4f48-929e-f639a098cc2e" />


### Result

* Code pushed to `main`
<img width="1913" height="1022" alt="Screenshot 2026-01-21 175110" src="https://github.com/user-attachments/assets/a1bb8bff-c055-43f3-b385-e74442bf3038" />

  
* Pipeline triggered automatically
* Application redeployed
* Live page updated without manual steps

### Live Application Screenshot

<img width="1905" height="1030" alt="Screenshot 2026-01-21 175121" src="https://github.com/user-attachments/assets/e7ca600a-3c18-4ccf-9ccd-a92de25c4bd7" />


---

## 12. Final Pipeline Success

The pipeline completed successfully with:

* Build
* Test
* Database execution
* Application deployment

---

## 13. Key Challenges & Solutions

| Challenge             | Resolution                   |
| --------------------- | ---------------------------- |
| Azure SQL unavailable | Used SQL Server on Azure VM  |
| SSL errors            | Used `sqlcmd -C`             |
| Secret variable empty | Used `env:` mapping          |
| Artifact not found    | Corrected artifact path      |
| WebDeploy mismatch    | Used correct deployment task |
| No app code           | Created minimal ASP.NET app  |

---

## 14. Final Outcome

* Fully functional CI/CD pipeline
* Automated build, test, DB execution, and deployment
* Real-world DevOps troubleshooting demonstrated
* Live application updates on every commit

---

## 15. Conclusion

This project demonstrates a **real, enterprise-style CI/CD implementation** using Azure DevOps, including handling:

* Subscription constraints
* Security challenges
* Deployment mismatches
* End-to-end automation

