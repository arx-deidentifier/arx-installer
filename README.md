# Installer for the ARX Data Anonymization Tool

This project contains configuration files for building the ARX installer.
The installer is based on BitRock InstallBuilder.

## Instructions

1. Place runnable JAR files for all platforms in the root of this repository.

2. Download JRE/JDKs from [here](https://installbuilder.com/java/) and place the folders `java-[platform]` in the `java` folder in the root of the repository. Current Java version: **21.0.3**.

3. Copy `java.xml` from one of the downloads into the folder `java`.

4. In `java.xml` replace *all* `<origin>` values according to the following scheme, for example:

   Replace:
   ```xml
   <origin>java-osx/*</origin>
   ```
   With:
   ```xml
   <origin>${build_project_directory}/java/java-osx/*</origin>
   ```
   
5. Add Windows and MacOS logos in `java.xml`

   Modify `java/java.xml`
   Find the `<createJavaLaunchers>` action and its `<javaLauncher>` element.

   Add these lines inside `<javaLauncher>`:
   
   ```xml
      <windowsExecutableIcon>${installdir}/logo.ico</windowsExecutableIcon>
      <osxApplicationBundleIcon>${installdir}/Resources/logo.icns</osxApplicationBundleIcon>
   ```

   For example:
   ```xml
   <createJavaLaunchers>
       <destination>${installdir}</destination>
          <javaLauncherList>
              <javaLauncher>
               ...
               <windowsExecutableIcon>${installdir}/logo.ico</windowsExecutableIcon>
               <osxApplicationBundleIcon>${installdir}/Resources/logo.icns</osxApplicationBundleIcon>
               ...
           </javaLauncher>
       </javaLauncherList>
   </createJavaLaunchers>
   ```

6. Update the version number in `arx.xml`.

7. Update the ARX version numbers in the repository root's `Info.plist`.

8. Build the installers using InstallBuilder. Note: Select "Windows" instead of "Windows x64" as the build target in the InstallBuilder UI.

9. For macOS apply the following [bugfix](https://git.eclipse.org/r/#/c/105553/1/features/org.eclipse.equinox.executable.feature/bin/cocoa/macosx/x86_64/Eclipse.app/Contents/Info.plist) manually after the app has been bundled:

   In `Info.plist` within `...installer.app.zip` replace:
   ```xml
   <array>
      <string>ar</string>
      <string>cs</string>
      ...
      <string>zh_TW</string>
      <string>zh</string>
   </array>
   ```
   With:
   ```xml
   <array>
      <string>en</string>
   </array>
   ```

10. Create hashes and signatures. Hashes can be created with **HashMyFiles** and signed with **Gpg4win**.

---

More details about [BitRock InstallBuilder](http://installbuilder.bitrock.com/)  
More details about [ARX](http://arx.deidentifier.org/)
