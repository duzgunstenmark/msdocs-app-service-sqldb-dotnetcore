# Deployment Guide

This guide provides comprehensive instructions for deploying the ASP.NET Core web application with SQL Database to Azure.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Deployment with Azure Developer CLI (azd)](#quick-deployment-with-azure-developer-cli-azd)
- [Manual Deployment to Azure](#manual-deployment-to-azure)
- [Local Development Setup](#local-development-setup)
- [Environment Configuration](#environment-configuration)
- [Database Migrations](#database-migrations)
- [Troubleshooting](#troubleshooting)

## Prerequisites

Before deploying this application, ensure you have:

- **Azure Account**: An active Azure subscription ([Create a free account](https://azure.microsoft.com/free/))
- **.NET 8 SDK**: Download from [dotnet.microsoft.com](https://dotnet.microsoft.com/download)
- **Azure CLI** (for manual deployment): Install from [docs.microsoft.com](https://docs.microsoft.com/cli/azure/install-azure-cli)
- **Azure Developer CLI** (for quick deployment): Install from [learn.microsoft.com](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)

## Quick Deployment with Azure Developer CLI (azd)

The Azure Developer CLI (azd) is the **recommended and fastest** way to deploy this application. It automatically provisions all required Azure resources and deploys your application.

### Step 1: Install Azure Developer CLI

Follow the installation instructions at [https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)

### Step 2: Clone or Fork the Repository

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/msdocs-app-service-sqldb-dotnetcore.git
cd msdocs-app-service-sqldb-dotnetcore
```

### Step 3: Log in to Azure

```bash
azd auth login
```

This will open a browser window for you to authenticate with your Azure account.

### Step 4: Deploy the Application

```bash
azd up
```

This single command will:
1. Prompt you to create an environment name (e.g., "myapp-prod")
2. Ask you to select an Azure subscription
3. Ask you to choose an Azure region (e.g., "eastus", "westeurope")
4. Provision all required Azure resources:
   - Azure App Service (web hosting)
   - Azure SQL Database
   - Azure Cache for Redis
   - Azure Key Vault (for secrets)
   - Virtual Network (for security)
5. Build and deploy your application
6. Run database migrations automatically

**Note**: If you encounter deployment errors, try a different Azure region (e.g., "centralus") as some resources may have regional availability constraints.

### Step 5: Access Your Application

After deployment completes, `azd` will display the application URL in the output. Visit that URL to see your running application!

### Subsequent Deployments

After making code changes, redeploy with:

```bash
azd deploy
```

This will only update your application code without re-provisioning infrastructure.

### Video Tutorial

🎥 Watch a step-by-step deployment walkthrough: [YouTube Tutorial](https://www.youtube.com/watch?v=JDlZ4TgPKYc)

## Manual Deployment to Azure

If you prefer more control over the deployment process, you can manually deploy to Azure.

### Step 1: Create Azure Resources

#### 1.1 Create Resource Group

```bash
az login
az group create --name myResourceGroup --location eastus
```

#### 1.2 Create SQL Database Server and Database

```bash
# Create SQL Server
az sql server create \
  --name myserver-uniquename \
  --resource-group myResourceGroup \
  --location eastus \
  --admin-user myadmin \
  --admin-password 'MyP@ssw0rd123!'

# Create SQL Database
az sql db create \
  --resource-group myResourceGroup \
  --server myserver-uniquename \
  --name myDatabase \
  --service-objective S0

# Allow Azure services to access the server
az sql server firewall-rule create \
  --resource-group myResourceGroup \
  --server myserver-uniquename \
  --name AllowAzureServices \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0
```

#### 1.3 Create App Service Plan and Web App

```bash
# Create App Service Plan
az appservice plan create \
  --name myAppServicePlan \
  --resource-group myResourceGroup \
  --sku B1 \
  --is-linux

# Create Web App
az webapp create \
  --name mywebapp-uniquename \
  --resource-group myResourceGroup \
  --plan myAppServicePlan \
  --runtime "DOTNETCORE:8.0"
```

#### 1.4 (Optional) Create Azure Cache for Redis

```bash
az redis create \
  --name myrediscache-uniquename \
  --resource-group myResourceGroup \
  --location eastus \
  --sku Basic \
  --vm-size c0
```

### Step 2: Configure Connection Strings

```bash
# Configure SQL Database connection string
az webapp config connection-string set \
  --name mywebapp-uniquename \
  --resource-group myResourceGroup \
  --connection-string-type SQLAzure \
  --settings MyDbConnection="Server=tcp:myserver-uniquename.database.windows.net,1433;Database=myDatabase;User ID=myadmin;Password=MyP@ssw0rd123!;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"

# Configure Redis connection string (if created)
az webapp config connection-string set \
  --name mywebapp-uniquename \
  --resource-group myResourceGroup \
  --connection-string-type Custom \
  --settings MyRedisConnection="myrediscache-uniquename.redis.cache.windows.net:6380,password=YOUR_REDIS_KEY,ssl=True,abortConnect=False"
```

### Step 3: Deploy the Application

#### Option A: Deploy from Local Machine

```bash
# Build and publish the application
dotnet publish -c Release -o ./publish

# Create a ZIP file
cd publish
zip -r ../app.zip .
cd ..

# Deploy to Azure
az webapp deployment source config-zip \
  --name mywebapp-uniquename \
  --resource-group myResourceGroup \
  --src app.zip
```

#### Option B: Deploy via GitHub Actions

See the [GitHub Actions documentation](https://docs.microsoft.com/azure/app-service/deploy-github-actions) for setting up continuous deployment.

### Step 4: Run Database Migrations

```bash
# SSH into the App Service container
az webapp ssh --name mywebapp-uniquename --resource-group myResourceGroup

# Once connected, run migrations
dotnet ef database update
```

## Local Development Setup

To run the application locally for development:

### Step 1: Set Up Local Database

You can use SQL Server Express, LocalDB, or a containerized SQL Server:

```bash
# Using Docker for SQL Server
docker run -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=YourStrong@Passw0rd' \
  -p 1433:1433 --name sql-server \
  -d mcr.microsoft.com/mssql/server:2022-latest
```

### Step 2: Configure Connection String

Update `appsettings.Development.json`:

```json
{
  "ConnectionStrings": {
    "MyDbConnection": "Server=localhost,1433;Database=DotNetCoreSqlDb;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;"
  }
}
```

### Step 3: Run Migrations

```bash
dotnet ef database update
```

### Step 4: Run the Application

```bash
dotnet run
```

The application will be available at `https://localhost:5093` or `http://localhost:5094`.

## Environment Configuration

### Required Configuration

The application requires the following configuration:

1. **MyDbConnection** (Connection String): SQL Database connection
2. **MyRedisConnection** (Connection String, Optional): Redis cache connection

### Configuration Sources

Configuration can be provided via:
- `appsettings.json` and `appsettings.Development.json`
- Environment variables
- Azure App Service Application Settings
- User Secrets (for local development)

### Using User Secrets (Local Development)

```bash
# Initialize user secrets
dotnet user-secrets init

# Set connection string
dotnet user-secrets set "ConnectionStrings:MyDbConnection" "Your-Connection-String-Here"
```

## Database Migrations

### How Migrations Work in Azure

This application uses Entity Framework Core migrations. When deployed via `azd`:

1. The `prepackage` hook in `azure.yaml` generates a migrations bundle
2. The bundle is included in the deployment package
3. App Service automatically runs the bundle on startup

### Creating New Migrations

```bash
# Create a new migration
dotnet ef migrations add YourMigrationName

# Apply migrations locally
dotnet ef database update
```

### Manual Migration in Azure

If you need to manually run migrations in Azure:

```bash
# Generate a migrations bundle
dotnet ef migrations bundle --runtime linux-x64 -o migrationsbundle

# Upload and run via SSH or KUDU
```

## Troubleshooting

### Common Issues and Solutions

#### Issue: "Cannot connect to SQL Database"

**Solutions:**
- Verify firewall rules allow your IP address or Azure services
- Check connection string format and credentials
- Ensure the database exists
- For Azure SQL, verify the server name ends with `.database.windows.net`

#### Issue: "azd up" fails with availability error

**Solution:**
Try deploying to a different Azure region:
```bash
azd env new
# Select a different region when prompted
azd up
```

#### Issue: Application shows 500 errors after deployment

**Solutions:**
- Check App Service logs:
  ```bash
  az webapp log tail --name mywebapp-uniquename --resource-group myResourceGroup
  ```
- Verify connection strings are configured correctly
- Check that database migrations ran successfully

#### Issue: Database migrations don't run automatically

**Solution:**
- Check the App Service startup command includes the migrations bundle
- Manually run migrations via SSH
- Verify the migrations bundle was included in the deployment

### Viewing Logs

#### Azure Portal
1. Navigate to your App Service in the Azure Portal
2. Select **Log stream** from the left menu
3. View real-time logs

#### Azure CLI
```bash
# Stream logs
az webapp log tail --name mywebapp-uniquename --resource-group myResourceGroup

# Download logs
az webapp log download --name mywebapp-uniquename --resource-group myResourceGroup
```

#### azd Commands
After deployment with azd:
- SSH: Use the URL displayed in the `postdeploy` hook output
- Logs: Use the log stream URL from the `postdeploy` hook output

### Getting Help

- **GitHub Issues**: [Report issues or ask questions](https://github.com/YOUR-REPO/issues)
- **Azure Documentation**: [Azure App Service docs](https://learn.microsoft.com/azure/app-service/)
- **Azure Developer CLI**: [azd documentation](https://learn.microsoft.com/azure/developer/azure-developer-cli/)

## Additional Resources

- [Tutorial: Deploy an ASP.NET Core and Azure SQL Database app to Azure App Service](https://learn.microsoft.com/azure/app-service/tutorial-dotnetcore-sqldb-app)
- [Azure Developer CLI Overview](https://learn.microsoft.com/azure/developer/azure-developer-cli/overview)
- [Entity Framework Core Migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/)
- [Azure App Service Documentation](https://learn.microsoft.com/azure/app-service/)
