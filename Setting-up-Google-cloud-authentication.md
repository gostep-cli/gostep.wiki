Gostep requires an Google cloud project that has Cloud functions API and Cloud storage service enabled and an account that can create a service account assigning project editor roles.

To setup authentication for your cloud functions project,

1. First login to your GCP account using gcloud CLI. Do `gcloud auth login` and follow the steps.
2. Then select the gcloud project that you want to create cloud functions. To get a list of gcloud projects use `gcloud projects list` or `gostep gcloud` projects. You can select a project by doing gcloud config set project <project id>.
3. Now you can create a service account credentials by giving it's name. `gostep auth init <SERVICE_ACCOUNT_NAME>`. If you are in a different directory you can use inside key to specify directory path. `gostep auth init <SERVICE_ACCOUNT_NAME> inside <WORKSPACE_DIR>`
4. Verify generated credentials by doing gostep auth show or if you are outside the workspace directory `gostep auth show inside <WORKSPACE_DIR>`.


[>>> Creating a gostep project](https://github.com/gostep-cli/gostep/wiki/Bootstrap-a-gostep-project)