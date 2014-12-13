# XDocReport 0.9.2

Released September 29, 2011 

## Prerequisites

Before downloading XDocReport JARs, you must understand that XDocReport is **modular** which is based on 3 modules : 

  - **document** : this module defines the document kind you wish used as source (docx, odt, ...). Every **fr.opensagres.xdocreport.document....jar** manages this module.
  - **template** : this module defines the script syntax (Velocity, Freemarker) you wish use in the document source (odt, docx...) to set the fields name, script for manage loop of items, condition... Every **fr.opensagres.xdocreport.template...jar** manages this module.
  - **converter** : this module defines the capability to convert the generated report (docx, odt...) to another format (PDF, XHTML...). Every **fr.opensagres.xdocreport.converter...jar** manages this module.

To use XDocReport to manage reporting you **must download** : 

  - required XDocReport API JARs :
    - **fr.opensagres.xdocreport.core**: XDocReport Core.
    - **fr.opensagres.xdocreport.document** : Document type API
    - **fr.opensagres.xdocreport.template**: Template engine API
    - **fr.opensagres.xdocreport.converter**: Converter API
  - the well XDocReport implementation of **document**, **template** and **converter** according to that you wish managed (odt, docx... with Freemarker/Velocity... and convert it with PDF, XHTML...).

## Downloads

XDocReport releases are consumable in 2 different formats:

### Release bundle

The XDocReport team provides release bundles hosted on the **[Downloads](http://code.google.com/p/xdocreport/downloads/list)** tab in ZIP. As XDocReport is modular, it exists a ZIP per configuration. For instance if you wish manage Docx with Velocity and convert your report to PDF, XHTML, you must download **[docxandvelocity.converters-0.9.2-sample.zip](http://code.google.com/p/xdocreport/downloads/list)**. This ZIP contains required XDocReport and dependant (POI,...) JARs and source code with sample. 

**Attention for PDF conversion**: for license raison, **we cannot set itext used for PDF in the samples** ZIP. So if you wish manage PDF conversion , please [download itext-2.1.7.jar](http://search.maven.org/#artifactdetails|com.lowagie|itext|2.1.7|jar) at hand on the Maven repository.

Here an array of XDocReport download according to you wish to do : 

### = Microsoft Office

<table>
  <tr><td>**Document**</td><td>**Template**</td><td>**Converter**</td></tr>
  <tr><td>Docx</td><td>Freemarker</td><td>*</td><td>**[docxandfreemarker-0.9.2-sample.zip](http://code.google.com/p/xdocreport/downloads/list)**</td></tr>
  <tr><td>Docx</td><td>Velocity</td><td>*</td><td>**[docxandvelocity-0.9.2-sample.zip](http://code.google.com/p/xdocreport/downloads/list)**</td></tr>
  <tr><td>Docx</td><td>Velocity</td><td>PDF/XHTML</td><td>**[docxandvelocity.converters-0.9.2-sample.zip](http://code.google.com/p/xdocreport/downloads/list)**</td></tr>
  <tr><td>PPTX</td><td>Velocity</td><td>PDF/XHTML</td><td>**[pptxandvelocity-0.9.2-sample.zip](http://code.google.com/p/xdocreport/downloads/list)**</td></tr>
</table>

### = Open/Libre Office

<table>
  <tr><td>ODP</td><td>Velocity</td><td>*</td><td>**[odpandvelocity-0.9.2-sample.zip](http://code.google.com/p/xdocreport/downloads/list)**</td></tr>
  <tr><td>ODT</td><td>Velocity</td><td>*</td><td>**[odtandvelocity-0.9.2-sample.zip](http://code.google.com/p/xdocreport/downloads/list)**</td></tr>
  <tr><td>ODT</td><td>Velocity</td><td>PDF/XHTML</td><td>**[odtandvelocity.converters-0.9.2-sample.zip](http://code.google.com/p/xdocreport/downloads/list)**</td></tr>
</table>

### Maven repository artifacts

The preferred method of "using" XDocReport is via Maven artifact repositories. Many build tools are able to interoperate with Maven repositories including Maven, Ivy, Gradle, etc.

XDocReport releases are available on [central Maven Repository](http://search.maven.org/#search|ga|1|xdocreport).

As explained below XDocReport is modular. You must choose : 

 - Your Document dependency
 - Your Template dependency
 - Your Converter dependency

### = Document Dependency =

If you wish use docx : 

```
<dependency>
  <groupId>fr.opensagres.xdocreport</groupId>
  <artifactId>fr.opensagres.xdocreport.document.docx</artifactId>
  <version>0.9.2</version>
</dependency>
```

If you wish use odt : 

```
<dependency>
  <groupId>fr.opensagres.xdocreport</groupId>
  <artifactId>fr.opensagres.xdocreport.document.odt</artifactId>
  <version>0.9.2</version>
</dependency>
```

### = Template Dependency =

If you wish use Freemarker : 

```
<dependency>
  <groupId>fr.opensagres.xdocreport</groupId>
  <artifactId>fr.opensagres.xdocreport.template.freemarker</artifactId>
  <version>0.9.2</version>
</dependency>
```

If you wish use Velocity : 

```
<dependency>
  <groupId>fr.opensagres.xdocreport</groupId>
  <artifactId>fr.opensagres.xdocreport.template.velocity</artifactId>
  <version>0.9.2</version>
</dependency>
```

### = Converter Dependency =

If you wish convert docx 2 PDF/XHTML : 

```
<dependency>
  <groupId>fr.opensagres.xdocreport</groupId>
  <artifactId>fr.opensagres.xdocreport.converter.docx.xwpf</artifactId>
  <version>0.9.2</version>
</dependency>
```

If you wish convert odt 2 PDF/XHTML  : 

```
<dependency>
  <groupId>fr.opensagres.xdocreport</groupId>
  <artifactId>fr.opensagres.xdocreport.converter.odt.odfdom</artifactId>
  <version>0.9.2</version>
</dependency>
```

## New Features

 - Manage advanced table, see [issue 36](http://code.google.com/p/xdocreport/issues/detail?id=36) and see explanation of advanced table for [docx](http://code.google.com/p/xdocreport/wiki/DocxReportingJavaMainListFieldAdvancedTable) and [odt](http://code.google.com/p/xdocreport/wiki/ODTReportingJavaMainListFieldAdvancedTable).
 - Fix big bug while loading of XDocReport configuration (template engine, converter, document) which was initialized every time a report was generated.
 - Support for OSGi and start the Eclipse RCP/RAP http://code.google.com/p/xdocreport/wiki/EclipseRAPRCP
 - fix problem with list of hyperlink with docx, see [issue 37](http://code.google.com/p/xdocreport/issues/detail?id=37)