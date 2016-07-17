# Related articles:
* [ReConfiger.config format](https://github.com/iivchenko/ReConfiger/wiki/ReConfiger.config-Format-v-1) 
* [GUI Design](https://github.com/iivchenko/ReConfiger/wiki/GUI-design)
* [Warnings](https://github.com/iivchenko/ReConfiger/wiki/Warnings)

# Tasks v 0.1:
 * **Preparations**
   * [Related issue](https://github.com/iivchenko/ReConfiger/issues/2)
   * Create GIT repository
   * Add MIT license   
   * Add Readme
   * Add .gitignore
   * Add empty Solution (ReConfiger)
   * Add add-in project 
   * Add add-in unit tests  
   * Add StyleCop 
   * Add CA 
   * Set Architecture
   * Add nuget shogunlib
   * Add nuget nunit
   * Continuous Integration (CI)
     * Check and choose good CI
     * Setup
        * Solution build 
        * Unit tests run
        * Installers build
 * **Create Templates**
   * UI
     * [GUI Design](https://github.com/iivchenko/ReConfiger/wiki/GUI-design)
     * Add main menu "ReConfiger"
     * Add menu item "Settings" (may be some other name)
     * Add Templates Window
     * Add Template Window 
     * Attache Templates Window to Settings menu item
   * Backend
     * Use Repository (XML) from ShogunLib (may be it should be implemented first in ShogunLib and finish article)
       * [ReConfiger.config format](https://github.com/iivchenko/ReConfiger/wiki/ReConfiger.config-Format-v-1) 
 * **Apply templates**
   * UI
     * [GUI Design](https://github.com/iivchenko/ReConfiger/wiki/GUI-design)
     * Добавить пункт меню Apply
     * Динамически наполнять пунктами меню по имени шаблонов
     * Пункты меню по имени шаблонов должны 
       * Запускать окно вейт (или самому создать или заюзать студиевское)
       * Применять шаблон
       * Закрывать окно вейт после применеия
 * **Action on Solution structure changed**
   * [Solution open/close](https://github.com/tom-englert/ProjectConfigurationManager/blob/master/ProjectConfigurationManager.Model/Solution.cs#L58)
   * Runtime changes
     * Project removed
     * Project renamed
     * Project added
     * Project unloaded
     * Project loaded
 * **Releasing**
   * Create user wiki page and add to the Add-In manifest (user docs: manual, guide)
   * Populate readme with link to the user guide  
 
# Tasks v 0.2:
 * **Investigate:**
   * Handle Build Configuration events project item set or unset from build
 * **Mark active template**
   * After template applied it should be marked in GUI so user can see which template is applied
   * In case of external change of build configuration unset mark
 * **Backward compatibility**
   * Implement backward compatibility mechanisms
   * Config Reader and Writer should be based on the ReConfiger.config version. It should not change format to a new one without permissions
   * Provide ability to update ReConfiger.config fromat from older to the newer version.
   * Relates to ReConfiger.config file
 * **Releasing**
   * Populate release notes in add-in
   * Populate release notes on wiki

# Tasks v 0.3:
* **Investigate**
  * How to create combobox for VS extensions
* Combobox
  * If buld configuration changed set the (Default) as a selected element
* Clone template
* [Warnings](https://github.com/iivchenko/ReConfiger/wiki/Warnings)
* Backward compatibility
  * Check so it works :exclamation: 
 * **Releasing**
   * Populate release notes in add-in
   * Populate release notes on wiki