# Terraform Actions (Key vault tfvars)

This composite action will initialise terraform and can run `plan`, `apply`, or `destroy` on repositories storing tfvars with module [terraform-azurerm-key-vault-tfvars](https://github.com/DFE-Digital/terraform-azurerm-key-vault-tfvars)

## Usage

The calling workflow's repository must be configured with GitHub Actions secrets

```sh
gh secret set TERRAFORM_BACKEND_VARS \
  --body "$(cat backend.vars)"
gh secret set TERRAFORM_STATE_STORAGE_ACCOUNT_NAME \
  --body "$TERRAFORM_STATE_STORAGE_ACCOUNT_NAME"
gh secret set TERRAFORM_STATE_RESOURCE_GROUP \
  --body "$TERRAFORM_STATE_RESOURCE_GROUP"

# These secrets need to be set for all environments (development, test, production)  
gh secret set AZURE_SUBSCRIPTION_ID \
  --env "$ENVIRONMENT" \
  --body "$AZURE_SUBSCRIPTION_ID"
gh secret set AZURE_TENANT_ID \
  --env "$ENVIRONMENT" \
  --body "$AZURE_TENANT_ID"
gh secret set AZURE_CLIENT_ID \
  --env "$ENVIRONMENT" \
  --body "$AZURE_CLIENT_ID"
gh secret set AZURE_KEYVAULT_TFVARS_RESOURCE_GROUP \
  --env "$ENVIRONMENT" \
  --body "$AZURE_KEYVAULT_TFVARS_RESOURCE_GROUP"
gh secret set AZURE_KEYVAULT_TFVARS_NAME \
  --env "$ENVIRONMENT" \
  --body "$AZURE_KEYVAULT_TFVARS_NAME"  
```

## Example caller workflow

```yml
# workflow.yml
name: Terraform Actions
on:
  workflow_dispatch:
    inputs:
      entrypoint:
        description: 'The entry point for the Terraform code'
        default: './terraform'
        required: false
      TERRAFORM_ACTION:
        type: choice
        description: 'The Terraform action to perform (plan, apply, or destroy)'
        required: true
        default: 'plan'
        options:
          - plan
          - apply
          - destroy
      TERRAFORM_ENV:
          type: choice
          description: "Select the Terraform workspace (development, test, production)"
          required: true
          default: 'development'
          options:
          - development
          - test
          - production

jobs:
  terraform-actions:
    name: Terraform ${{ inputs.TERRAFORM_ACTION }} on ${{ inputs.TERRAFORM_ENV }}
    runs-on: ubuntu-latest
    defaults:
      run:
        shell: bash
        working-directory: ${{ inputs.entrypoint }}
    permissions:
      id-token: write
    steps:
        - uses: DFE-Digital/terraform-linting-actions/.github/actions/actions-kv-tfvars@v1.0.0
          with:
            entrypoint: './terraform'
            TERRAFORM_ACTION: ${{ inputs.TERRAFORM_ACTION }}
            TERRAFORM_ENV: ${{ inputs.TERRAFORM_ENV }}
            AZURE_KEYVAULT_TFVARS_RESOURCE_GROUP: ${{ secrets.AZURE_KEYVAULT_TFVARS_RESOURCE_GROUP }}
            AZURE_KEYVAULT_TFVARS_NAME: ${{ secrets.AZURE_KEYVAULT_TFVARS_NAME }}
            AZURE_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
            AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
            AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
            TERRAFORM_BACKEND_VARS: ${{ secrets.TERRAFORM_BACKEND_VARS }}
            TERRAFORM_STATE_STORAGE_ACCOUNT_NAME: ${{ secrets.TERRAFORM_STATE_STORAGE_ACCOUNT_NAME }}
            TERRAFORM_STATE_RESOURCE_GROUP: ${{ secrets.TERRAFORM_STATE_RESOURCE_GROUP }}
```
