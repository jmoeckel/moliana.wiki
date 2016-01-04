This instance converts content of a `Report` instances to different file formats.

### Functions
* `report_to_html(report)`:
  Based on contents of a report instance, an HTML file is generated.
  Files location is given by reports name and path.

  **Argument:**
  * `report` (*Report*):
      Instance, that is converted into an HTML file.

  **Returns:**
  If generation was successful, `TRUE` is returned.

* `html_to_report(html)`:
  Contents of a HTML file are converted into a report instance.

  **Argument:**
  * `html` (*string*):
    path to a report-html, which is converted into a report instance.

  **Returns:**
  * `report` (*Report*):
     resulting instance of the conversion.

* `html_to_report_attributes(html)`:  
    Contents of a HTLM file are converted into a report instance attributes.

    **Argument:**
    * `html` (*string*):
      path to a report-html, which is converted into a report instance.

    **Returns:**
    * `name, path, disp, cont, meta, mode` (*Attributes of Report*):  
        resulting instance attributes of the conversion.
