# How to Submit a New Plugin

## Step 1: Fork the Repository
- Fork the repository on GitHub to your account.
![image](https://github.com/user-attachments/assets/aa9327ed-1d7c-416d-815f-fdeaad709564)

## Step 2: Clone the Repository Locally
- Clone the forked repository to your local machine. For example, you can use the built-in Git tools in Visual Studio (VS) to perform the clone operation.
![image](https://github.com/user-attachments/assets/e6f209d7-ab79-4163-9012-25bde128952c)
![image](https://github.com/user-attachments/assets/a8699ed3-6cd8-4d7f-acc4-85793822184d)
![image](https://github.com/user-attachments/assets/2f5add45-57b1-44c8-af5f-b79ad091446e)

## Step 3: Add Your Plugin
1. Navigate to the `src` directory. This is where plugin source code resides.
![image](https://github.com/user-attachments/assets/cf8173b6-57a1-4a4e-ae50-bc9a51ee8d19)
2. Create a new folder for your plugin:
   - The folder name **must match your plugin's name and project name**. If they differ, modify them to be the same.
   - Ensure the name is in **English**.
![image](https://github.com/user-attachments/assets/1e1e3451-8dab-4fa7-9387-178f88726039)
3. Copy your code files and the `.csproj` file into this new folder.
![image](https://github.com/user-attachments/assets/d0648578-b9a2-4de5-bade-db3e6b4728ac)

## Step 4: Add the Plugin to the Solution
1. In Visual Studio, right-click the solution and select **Add > Existing Project**.
![image](https://github.com/user-attachments/assets/80318c51-e86b-4788-8b4a-bf321276f2e0")
![image](https://github.com/user-attachments/assets/2a99326b-07b6-4f7c-95a7-a2216f1ed41b)
2. Select the `.csproj` file in your plugin folder and click **Open**.
![image](https://github.com/user-attachments/assets/ac50e509-b875-4856-9988-0084822a5d7c)

## Step 5: Edit the Project File
1. Right-click your project and select **Edit Project File**.
![image](https://github.com/user-attachments/assets/67228683-f8af-4498-9c5c-94f654274cc6)
2. Add the following content to your project file:
   ```xml
   <Project Sdk="Microsoft.NET.Sdk">

       <Import Project="..\..\template.targets" />

   </Project>
   ```
![image](https://github.com/user-attachments/assets/b0a6b086-32e8-4641-a1d4-3de1e7594f78)

3. Save the file.
   - **Note**: This step is required only if your plugin has no dependencies other than TShock.

## Step 6: Add Readme and Manifest Files
1. Add a `README` file for your plugin:
   - For Chinese content, name it `README.md`.
   - For English, name it `README.en-US.md`.
   - For Spanish, name it `README.es-ES.md`.
   Note that it should be `en-US`, not `en_US`.

   | Language       | File Name Example |  
   |----------------|-------------------|  
   | Deutsch        | `de-DE`           |  
   | English (PT)   | `en-PT`           |  
   | Español        | `es-ES`           |  
   | Français (FR)  | `fr-FR`           |  
   | Français (QC)  | `fr-QC`           |  
   | Bahasa Indonesia | `id-ID`         |  
   | Italiano       | `it-IT`           |  
   | 日本語          | `ja-JP`          |  
   | Polski         | `pl-PL`           |  
   | Português (BR) | `pt-BR`           |  
   | Português (PT) | `pt-PT`           |  
   | Русский (RU)   | `ru-RU`           |  
   | Русский (UA)   | `ru-UA`           |  
   | Tokipona       | `tok`             |  
   | Türkçe         | `tr-TR`           |   
   | English (US)   | `en-US`           |  
   - Ensure the formatting follows existing examples for consistency.
![image](https://github.com/user-attachments/assets/2a85196b-2fd8-4123-8f24-44080505d6a2)

2. Add a `manifest.json` file. Here’s an example:

```json
{
  "README.en-US": {
    "Description": "World Reversal and Placing Mines Anywhere"
  },
  "README.es-ES": {
    "Description": "Inversión del Mundo y Colocación de Minas en Cualquier Lugar"
  },
  "README": {
    "Description": "世界反转和全图放置地雷插件"
  }
}
```
![image](https://github.com/user-attachments/assets/0aa7d01c-c940-40fc-b0e3-59869a5ab1dc)
   - **Minimum requirement**: Include both Chinese and English descriptions.

## Step 7: Code Guidelines
- Use the following format for your plugin version:
  ```csharp
  public override Version Version => new Version();
  ```
![image](https://github.com/user-attachments/assets/8e14be6c-3f3c-4ba8-b617-c9e0e52e41da)
- When updating your plugin:
  - Document update notes in the `README`.
  - Update the version number.
- **Avoid using Chinese characters in variable names.**
- **Do not use dangerous features or backdoors.**
- Minimize the use of multithreading.
- Consider using **LazyAPI** for improved functionality (refer to another guide).
- For internationalization (i18n):
  - Use LazyAPI to support i18n for configuration files.
  - Refer to a separate guide for details.

## Step 8: Stage and Commit Your Changes
1. In Visual Studio, click **Git > Commit or Stash**.
![image](https://github.com/user-attachments/assets/066478a1-5c62-48e6-bc9f-eaf94969a8e3)
2. Add your changes by clicking the "+" button.
3. Write a commit message summarizing your updates.
![image](https://github.com/user-attachments/assets/6d9e1056-98fc-4dba-9c8a-edc9d2fad9d8)
4. Push or synchronize your changes to your forked repository.
![image](https://github.com/user-attachments/assets/859084ea-92f9-4577-ba73-8f128ada7cf3)

## Step 9: Go back to the homepage
   You'll find that you have additional content compared to the source repository.  
   ![Go back](https://github.com/user-attachments/assets/8e0556df-5f64-457d-8ea2-21239243435a)  
   ![pr](https://github.com/user-attachments/assets/1701ba15-8473-4d03-bc44-655e9854cbb5)

## Step 10: PR Submission Guide

### PR Type Reference Table

| **Title**              | **Applicable Labels**                         | **Description**                       |
|------------------------|-----------------------------------------------|---------------------------------------|
| Plugin/Feature         | Feat, Add, feature, feat, add                | For adding new plugins or features.   |
| Bug Fix                | fix, Fix, 修复                                | For fixing bugs.                      |
| Documentation          | README, 文档                                 | For documentation updates.            |
| Update                 | update, Update, 更新                          | For general updates.                  |
| Workflow               | Workflow, Action, 工作流                      | For workflow-related updates.         |

### Example Usage
- If you are submitting a documentation update, use the title `README` and select a corresponding label, such as `README` or `文档`.
- Refer to the table above to choose the correct title and label based on your submission type.

![image](https://github.com/user-attachments/assets/facf13ec-5537-455b-86d2-4a33607611a4)



