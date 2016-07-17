# Related articles:
* [ReConfiger.config format](https://github.com/iivchenko/ReConfiger/wiki/ReConfiger.config-Format-v-1) 
* [GUI Design](https://github.com/iivchenko/ReConfiger/wiki/GUI-design)

# Tasks v 0.5:
 * **Investigate:**
   * How to create menus for VS extensions
   * How to create tool windows for VS extensions
   * Handle events of Solution [load\unload, open\close](https://github.com/tom-englert/ProjectConfigurationManager/blob/master/ProjectConfigurationManager.Model/Solution.cs#L58)
   * Read\Write Solution build configuration
   * How to create VSIX package
   * Do we need install shield installer 
   * Do VS has wait window?
 * **Preparations**
   * Create GIT repository
   * Add MIT license 
   * Add license file and add to the Add-In manifest
   * Add Readme
   * Add .gitignore
   * Add empty Solution (ReConfiger)
   * Add add-in project
   * Add VS package element
   * Remove key
   * Add add-in unit tests
   * Fill VSIX manifest
     * Add icons
       * Help\about
          * To Extension 
          * To Extension preview
          * [InstalledProductRegistration("#110", "#112", "1.0", IconResourceID = 400)] // Info on this package for Help/About
   * :exclamation: VSIX installer ?
   * :exclamation: WiX installer ?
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
   * Add release notes file and add to the Add-In manifest  
   * Create user wiki page and add to the Add-In manifest (user docs: manual, guide)
   

# Tasks v 1.0:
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