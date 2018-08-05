## Example

    function amiget_package(packageName, version):
      enter a temporary directory
      wget http://repo.amiget.org/<packageName>.<version>.lha

      extract fileList from amiget_meta 

      for each file in fileList:
        if file exists in filesystem:
          if file in filesystem is identical:
            register this file
            continue
          else:
            if existing file is registered for another package:
              display conflict report
            abort

        extract file from archive
        move to file system