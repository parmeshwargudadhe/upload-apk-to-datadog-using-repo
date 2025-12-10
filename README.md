# upload-apk-to-datadog-using-repo
## Release pipeline setup for uploading app to datadog using pipeline:

### Task 1 (Azure CLI): Display Name: Azure CLI (Disabled)
Azure Resource Manager connection: practice
Script Type: PowerShell
Inline Script:
```
az storage file download `
  --account-name "$env:STORAGE_ACCOUNT_NAME" `
  --account-key "$env:STORAGE_ACCOUNT_KEY" `
  --share-name "fileshare" `
  --path "gmail.apk" `
  --dest "./gmail.apk"
```
### Task 2 (Command line): Display Name: Install NPM
```
npm install -g @datadog/datadog-ci
```
### Task 3 (Command line): Display Name: NPX Datadog CI
```
npx datadog-ci
```
### Task 4 (Command line): Display Name: Print Variables (Disable if not required)
```
echo "DD_API_KEY: $DD_API_KEY"
echo "DD_APP_KEY: $DD_APP_KEY"
```
### Task 5 (Command line): Display Name: Upload APK to DD Mobile App
```
ls -la "$(System.DefaultWorkingDirectory)/practice"
datadog-ci synthetics upload-application \
  --apiKey "$(DD_API_KEY)" \
  --appKey "$(DD_APP_KEY)" \
  --datadogSite us5.datadoghq.com \
  --mobileApplicationId f446cf18-4db7-47d3-bbcc-f29920a7a600 \
  --mobileApplicationVersionFilePath "$(System.DefaultWorkingDirectory)/_practice/gmail.apk" \
  --versionName "9.1.0"
  --latest
```
