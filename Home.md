Welcome to the Openshift Container Platform
# AEC Open Shift | Lab Guide
## Contents
<!-- TOC -->

1. [Workshop Architecture and Objective](https://github.com/ShivaniThadiyan/openshift-container-platform/wiki/Home/#workshop-architecture-and-objective)
   1. [Labs Objective](https://github.com/ShivaniThadiyan/openshift-container-platform/wiki#labs-objective)	
   2. [Workshop Architecture after deploying ARM Template](https://github.com/ShivaniThadiyan/openshift-container-platform/wiki#workshop-architecture-after-deploying-arm-template)	
2. [Lab 1: Introduction to Azure Portal](#lab-1-introduction-to-azure-portal)	
   1. [Exercise 1: Log into your Azure Portal](#exercise-1-log-into-your-azure-portal)
   2. [Exercise 2: Verify access to the Subscription](#exercise-2-verify-access-to-the-subscription)	
3. [Lab 2: Deploying Open Shift cluster using ARM templates](#lab-2-deploying-open-shift-cluster-using-arm-templates)
   1. [Exercise 1: Create an Azure AD Application](#exercise-1-create-an-azure-ad-application)
   2. [Exercise 2: Create a Keyvault](#exercise-2-create-a-keyvault)
   3. [Exercise 3: Deploy Openshift Cluster using ARM Template](#exercise-3-deploy-openshift-cluster-using-arm-template)
   4. [Exercise 4: Configure Azure AD Authentication](#exercise-4-configure-azure-ad-authentication)
4. [Lab 3: Deploying workload on Openshift](#lab-3-deploying-workload-on-openshift)
   1. [Exercise 1: Deploy a 2 Tier Node JS Application on Open Shift](#exercise-1-deploy-a-2-tier-node-js-application-on-open-shift)
   2. [Exercise 2: Installing OpenShift CLI](#exercise-2-installing-openshift-cli)
   3. [Exercise 3: Deployment in OpenShift using CLI](#exercise-3-deployment-in-openshift-using-cli)
   4. [Exercise 4: Create an App using Docker build](#exercise-4-create-an-app-using-docker-build)
5. [Lab 4: Integration of ACR with OpenShift](#lab-4-integration-of-acr-with-openshift)
   1. [Exercise 1: Integrate ACR with OpenShift](#exercise-1-integrate-acr-with-openshift)
<!-- /TOC -->

## Workshop Architecture and Objective
 As part of Hand on Lab, you will get following details via email. Make a note of these details as these shall be leveraged throughout the lab exercise
- Azure Access: Azure Username and Password (Default Password, Change at first login)

### Labs Objective
During this lab, you will deploy Open Shift cluster on Azure and integrate Azure AD Authentication and Azure Container Registry into Open Shift. Detailed steps to achieve this is as follows.
- Get Familiar with Azure Portal and Ansible Tower UI
-	Create an Azure AD Application for Authentication
-	Create a key vault to store SSH Key
-	Deploy Open Shift using ARM Template
-	Configure Azure AD Authentication
-	Deploy 2 Tier App on Open Shift
-	Integration of Azure Container Registry with Open Shift

### Workshop Architecture after deploying ARM Template
Following illustrates the architecture in your Azure deployment after completion of exercise’s part of workshop.

![workshop_arch](https://github.com/ShivaniThadiyan/openshift-container-platform/blob/master/images/1workshop_arch.jpg)