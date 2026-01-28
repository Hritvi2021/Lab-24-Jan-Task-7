# Lab-24-Jan-Task-7

# View Environment Variables
 1. Linux: printenv or echo $VARIABLE_NAME
 2. Windows: set or echo %VARIABLE_NAME%

<img width="1366" height="768" alt="Screenshot (53)" src="https://github.com/user-attachments/assets/8d67d83f-6b29-446b-ae22-2a5349f19bbf" />

# Create Custom Variables
 1. Linux: VARIABLE_NAME=value (temporary) or export VARIABLE_NAME=value (persistent in current session)
   - Temporary
     bash
     MY_VAR="Hello,World!"
     echo $MY_VAR
   - Export variable
     bash
     export APP_ENV="dev"
     echo $APP_ENV  
 2. Windows: set VARIABLE_NAME=value (temporary) or setx VARIABLE_NAME value (persistent)

<img width="1366" height="768" alt="Screenshot (54)" src="https://github.com/user-attachments/assets/5b201432-aaf6-4a70-b977-5eb374abb4dc" />

# Modify PATH Variable
 1. Linux: export PATH=$PATH:/new/path
   - To check current PATH
    bash
    echo $PATH
   - Add a Directory
     bash
     export PATH=$PATH:/opt/myapp/bin
 2. Windows: set PATH=%PATH%;C:\new\path

<img width="1366" height="768" alt="Screenshot (55)" src="https://github.com/user-attachments/assets/adc98538-2aa0-485c-ba50-acd2bc4f9ff2" />

# Make Variables Persistent
 1. Linux: Add export VARIABLE_NAME=value to ~/.bashrc or ~/.profile
    - For a singal user (edit ~/.bash_profile)
       bash
      export MY_VAR="persistentValue"
      export PATH=$PATH:/opt/myapp/bin
      Apply changes use (source ~/.bashrc)
    - For all users (edit /etc/environment OR /etc/profile)
 2. Windows: Use setx command or System Properties > Environment Variables

<img width="1366" height="768" alt="Screenshot (56)" src="https://github.com/user-attachments/assets/37df7cd8-518a-4bf1-bc4c-ee6674458801" />

# Test Changes
1. Linux: echo $VARIABLE_NAME or printenv VARIABLE_NAME
   - For Vrify variable
     bash
     echo $MY_VAR
  - For Varify path
    bash
    which myapp
2. Windows: echo %VARIABLE_NAME% or set VARIABLE_NAME

<img width="1366" height="768" alt="Screenshot (57)" src="https://github.com/user-attachments/assets/dba791a5-a290-4944-b941-13f20d6dc535" />

 # Debug PATH Issues
  1. Linux: echo $PATH and check for correct paths
     - echo $PATH = To check missing path
     - exxport = To work in terminal but not in script
  2. Windows: echo %PATH% and check for correct paths
