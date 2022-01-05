First clone the repo using git into some directory (Figure 1) and open the project in IntelliJ (Figure 2). Because this is a Gradle project, all the dependencies should be downloaded when the IDE loads the project. It is finished loading when the background processes are complete and the "Gradle sync finished" displays in the IDE as seen below (Figure 3). Next select the following option from the Gradle window:

<kbd>astra-intellij-plugin</kbd> > <kbd>Tasks</kbd> > <kbd>intellij</kbd> > <kbd>buildPlugin</kbd> > <kbd>Run</kbd> 

Wait for the "Build Success" message to print in the Run tool window console (Figure 4), then manually install the plugin build zip from the build folder in the project directory (Figure 5).

<kbd>astra-ide-plugin</kbd> > <kbd>build</kbd> > <kbd>distributions</kbd> > <kbd>DataStax Astra for JetBrains-[version].zip</kbd> > 

**Figure 1:**
[[images/git_clone.png]]

**Figure 2:**
[[images/open_project.png]]

**Figure 3:**
[[images/build_project.png]]

**Figure 4:**
[[images/build_success.png]]

**Figure 5:**
[[images/build_import.png]]