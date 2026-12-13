# ph-oton-bootstrap3

<!-- ph-badge-start -->
[![Sonatype Central](https://maven-badges.sml.io/sonatype-central/com.helger.photon/ph-oton-bootstrap3-parent-pom/badge.svg)](https://maven-badges.sml.io/sonatype-central/com.helger.photon/ph-oton-bootstrap3-parent-pom/)
[![javadoc](https://javadoc.io/badge2/com.helger.photon/ph-oton-bootstrap3/javadoc.svg)](https://javadoc.io/doc/com.helger.photon/ph-oton-bootstrap3)

> If this project saved you some time or made your day a little easier, a star would mean a lot — it helps others find it too.
<!-- ph-badge-end -->

This set of Java libraries forms a package to build Java web applications.

Contained subprojects are:
* ph-oton-bootstrap3-bom - the BOM with all ph-oton-bootstrap3 artifacts
* ph-oton-bootstrap3 - Java Wrapper for the Bootstrap 3.x controls
* ph-oton-bootstrap3-uictrls - special UI controls for Bootstrap 3
* ph-oton-bootstrap3-pages - predefined UI pages with Bootstrap 3 styling
* ph-oton-bootstrap3-stub - Servlet stub for Bootstrap 3 web applications
* ph-oton-bootstrap3-demo - a standalone demo web application to be run in Tomcat or in provided Jetty

# Requirements

* Java 17+ is required for building 
* Application server requirement JakartaEE 10:
    * At least Tomcat 10.1
    * Jetty 12.x with AnnotationConfiguration enabled
      
## Maven usage

Replace `x.y.z` with the effective version number.

```xml
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.helger.photon</groupId>
        <artifactId>ph-oton-bootstrap3-bom</artifactId>
        <version>x.y.z</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
```

Note: prior to v10.2.3 there was no dedicated BOM and `ph-oton-bootstrap3-parent-pom` had to be imported instead.

### Bootstrap 3

To use Bootstrap 3 front end use:

```xml
  <dependencies>
    <dependency>
      <groupId>com.helger.photon</groupId>
      <artifactId>ph-oton-bootstrap3-stub</artifactId>
    </dependency>
  </dependencies>
```

See the submodule `ph-oton-bootstrap3-demo` for a working example project with Bootstrap 3 UI.

## News and noteworthy

v10.2.4 - work in progress
* Requires at least ph-commons 12.9.2
* Added the new class `CPhotonBootstrap3Version` in `ph-oton-bootstrap3` with the constants `BUILD_VERSION` and `BUILD_TIMESTAMP`, read from the build-time generated `ph-oton-bootstrap3-version.properties`

v10.2.3 - 2026-11-14
* Added the new BOM artifact `ph-oton-bootstrap3-bom` that contains only the ph-oton-bootstrap3 artifacts.
  It should be used instead of `ph-oton-bootstrap3-parent-pom` for importing.

v10.2.2 - 2026-11-11
* Requires at least ph-oton 10.8.0
* Requires at least ph-commons 12.6.0
* **Incompatible change**: `BootstrapPagesMenuConfigurator.addAppInfoItems`, the constructors of `BasePageAppInfoWebSiteResourceBundles` and its method `getResBundleMgr ()` now use `IWebSiteResourceBundleManager` instead of `WebSiteResourceBundleManager`.
  This is source compatible but requires a recompilation.
  See [phax/ph-oton#59](https://github.com/phax/ph-oton/issues/59)
* The module `ph-oton-bootstrap3-demo` is no longer published to Maven Central

v10.2.1 - 2026-08-30
* Updated to ph-oton 10.4.0 - contains DataTables 3.0.2 and the current plugin versions
* Updated the bundled Bootstrap 3 DataTables resources to DataTables 3.0.2 and the current plugin versions, and removed the superseded ones
* **Breaking API change**: removed the enum entries `EDataTablesB3JSPathProvider.DATATABLES_SEARCH_PANES_BOOTSTRAP3` and `DATATABLES_STATE_RESTORE_BOOTSTRAP3`.
  SearchPanes and StateRestore are not yet ported to DataTables 3, so ph-oton 10.4.0 no longer contains the version constants nor the resources for them.

v10.2.0 - 2026-07-27
* Updated to ph-oton 10.3.0
* Using ph-oton-icon 1.0.1
* Removed OSGI bundling

v10.1.2 - 2026-02-21
* Updated to ph-oton 10.2.0

v10.1.1 - 2026-01-10
* Updated to ph-oton 10.1.2
* Made sure all package names are "bootstrap3" and not just "bootstrap"

v10.1.0 - 2025-11-16
* Updated to Jetty 12.1.4
* Updated to ph-commons 12.1.0
* Using JSpecify annotations

v10.0.0 - 2025-08-25
* Requires Java 17 as the minimum version
* Updated to ph-commons 12.0.0
* Updated to Jetty 12.1.0

v9.2.3 - 2024-08-09
* Updated to DataTables 2.1
* Extracted from ph-oton

---

My personal [Coding Styleguide](https://github.com/phax/meta/blob/master/CodingStyleguide.md) |
It is appreciated if you star the GitHub project if you like it.
