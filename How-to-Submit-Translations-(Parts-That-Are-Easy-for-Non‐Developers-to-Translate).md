# Edit/Submit the Readme:

1. **Fork**  
   ![fork](https://github.com/user-attachments/assets/ef7b597a-5350-4a8b-a120-a1ee7b347c49)

2. **Locate the part you wish to translate**  
   ![Then locate](https://github.com/user-attachments/assets/2cc80760-4d96-44f0-acb4-485046ac3dfd)

   For example:  
   ![For example](https://github.com/user-attachments/assets/29ed7fcd-f9bb-44f3-b6e6-8615991135ab)

3. **Add file**  
   ![add file](https://github.com/user-attachments/assets/e2a444e3-0f91-423b-83f3-5476c4bbd0b4)

4. **Click here to edit the text.**  
   ![修正](https://github.com/user-attachments/assets/f8f49870-7a6b-4e3d-913a-187dfa98da7a)

5. If it is in English, the file name would be `README.en-US.md`.  
   ![README en-US md](https://github.com/user-attachments/assets/4d1fbb6a-1ae5-43f9-98c5-d92775cc4992)

6. **Translate the text and then click this.**  
   ![Translate](https://github.com/user-attachments/assets/2441b8b2-5362-4814-aa36-50271446e2e4)

7. **Go back to the homepage**  
   You'll find that you have additional content compared to the source repository.  
   ![Go back](https://github.com/user-attachments/assets/8e0556df-5f64-457d-8ea2-21239243435a)  
   ![pr](https://github.com/user-attachments/assets/1701ba15-8473-4d03-bc44-655e9854cbb5)

8. **PR**  
   Write `doc:xxxxxxxxxxxxxxxx`, which indicates that this is an update to the documentation. Then click on *PR* (Pull Request), and wait for the repository administrator to review it.  
   ![pr2](https://github.com/user-attachments/assets/5d964ddc-4da2-4ef8-a3ea-92eeefd85e5b)

# Translate/Edit and Submit the Plugin Translation File (.pot):
You can directly use [crowdin](https://crowdin.com/project/tshock-chinese-plugin) for translation! With CrowdIn, you don't need to go through the steps below
The "fork" and "pr" sections, please refer to the above.

If you find a `.pot` file in the `I18n` folder of a plugin but don't see the corresponding language's `.po` file, you can translate it.  
Download the file and there are two ways to translate it:  
![一个没翻译的pot文件](https://github.com/user-attachments/assets/63256c96-995e-4bf1-9f6f-1a81a828b8d9)

1. **Open it using [Poedit](https://poedit.net/)**.  
   Click below to select the language you want to translate.  
   ![准备翻译](https://github.com/user-attachments/assets/03393800-fcd1-4c4a-92d0-a648e87093b6)  
   Translate line by line.  
   ![逐行翻译](https://github.com/user-attachments/assets/5da97466-8e1e-42fa-b8cd-da59ddf264c6)  
   After saving, you'll get a `.po` translation file.  
   ![得到 po](https://github.com/user-attachments/assets/783aecc8-d174-42c5-89de-fb1c94a0ba1b)

2. **Alternatively, you can edit the file directly as a text file.**  
   ![记事本打开pot](https://github.com/user-attachments/assets/86f780af-04af-41d4-9296-6425d308851c)  
   Fill in the translation within `msgstr`.  
   ![文本翻译](https://github.com/user-attachments/assets/7a40d017-7b9d-42df-9adb-db8b9048c5c7)  
   After completing, rename the `.pot` file to a `.po` file.

3. **If it's a translation fix**, download the existing `.po` file from the repository, and follow the same process as steps 1 and 2.  
   You can also edit it directly on GitHub.

4. **The most important step:** Rename the resulting `.po` file according to the examples below.  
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
   | 中文            | `zh-CN`          |  
   | English (US)   | `en-US`           |  

5. **Upload and Submit**  
   Then click here to upload it, and once completed, submit a PR.  
   ![image](https://github.com/user-attachments/assets/428435f4-a866-402a-a4ae-f1afde819470)
