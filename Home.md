ReConfiger is an add-in for Visual Studio (2013 and 2015) that enables fast switching (using custom templates) of Solution Build configurations.

Settings, Templates and Warnings will be stored in the XML format file ReConfiger.config. ReConfiger.config will be stored on the same level with Solution file.

Add-In will be displayed as a set of VS menus. First menu will reside in VS main menu. Sumb menu will have three item. First will be warnings (if there are no warnings so this menu will not be displayed). Second item (dynamic items) will be set of available templates for current solution. Third item will be settings.

**TODO**
* Add GUI design
* Add Warnings
* Add class diagram
* Finish ReConfiger.config format
* Finish release v 1.0 planning


**Pages:**
* [ReConfiger.config format](https://github.com/iivchenko/ReConfiger/wiki/ReConfiger.config-Format) 
* [GUI Design](https://github.com/iivchenko/ReConfiger/wiki/GUI-design)
* [Warnings](https://github.com/iivchenko/ReConfiger/wiki/Warnings)
* [Notes](https://github.com/iivchenko/ReConfiger/wiki/Notes)
* Releases planning
  * [v 1.0](https://github.com/iivchenko/ReConfiger/wiki/Release-v-1.0-planning)
  * [v 1.1](https://github.com/iivchenko/ReConfiger/wiki/Release-v-1.1-planning)

Additional materials:
 * [Solution events sample](https://github.com/tom-englert/ProjectConfigurationManager/blob/master/ProjectConfigurationManager.Model/Solution.cs#L58)
 * MSDN VS Extension API 
   * [Solution Interface](https://msdn.microsoft.com/en-us/library/envdte.solution.aspx)
   * [SolutionBuild Interface](https://msdn.microsoft.com/en-us/library/envdte.solutionbuild.aspx?f=255&MSPPError=-2147217396)
   * [SolutionConfigurations Interface](https://msdn.microsoft.com/en-us/library/envdte.solutionconfigurations.aspx)