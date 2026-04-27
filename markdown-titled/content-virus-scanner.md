# Content Virus Scanner

_Source HTML: dg_content_virus_scanner.html_

Content Virus Scanner

Content Virus Scanner

Out-of-the-box, the content virus scanner implementation or the antivirus software is not shipped with Codebeamer. Using [File Upload Listener](../../codebeamer/developers_guide/7101162.html#wwID0EGSNFB "File Upload Listener"), you can implement an integrated virus scan programming interface.

Example Implementation: ClamAVFileUploadListener

The following example demonstrates how to use the FileUploadListener API to scan uploaded files for viruses with [ClamAV](https://www.clamav.net/) antivirus.

Requirements

[ClamAV](https://www.clamav.net/) virus scanner must be installed on the server where Codebeamer runs. See [Installing ClamAV](https://docs.clamav.net/manual/Installing.html) for detailed instructions.

Implementation Guidelines

Refer to [Add virus scanner FileUploadListener](https://github.com/intland/custom-development/pull/8/files) on GitHub for a full implementation example. As a reference, see the following Java interface:

``` Preformatted
package com.intland.customization;

import java.nio.file.Path;

import org.springframework.stereotype.Component;

import com.intland.codebeamer.event.FileUploadEventData;
import com.intland.codebeamer.event.FileUploadListener;
import com.intland.codebeamer.event.util.VetoException;

import xyz.capybara.clamav.ClamavClient;
import xyz.capybara.clamav.ClamavException;
import xyz.capybara.clamav.commands.scan.result.ScanResult;

@Component
public class ClamavFileUploadListener implements FileUploadListener {

    private final ClamavClient clamavClient;

    public ClamavFileUploadListener() {
        this.clamavClient = new ClamavClient("127.0.0.1");
    }

    @Override
    public void fileUploaded(FileUploadEventData event) throws VetoException {
        try {
            Path filePath = event.getSource().toPath();
            ScanResult scanResult = clamavClient.scan(filePath);
            if (scanResult instanceof ScanResult.VirusFound virusFound) {
                throw new VetoException("Virus found during scan: " + virusFound.getFoundViruses());
            }
        } catch (ClamavException ex) {
            throw new VetoException(ex);
        }
    }
}
```

Was this helpful?
