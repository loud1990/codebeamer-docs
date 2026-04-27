# File Upload Listener

_Source HTML: 7101162.html_

File Upload Listener

Overview

This page is created in order to describe how to add listener into the Listener API which runs after the file uploaded but before it's saved.

``` Preformatted

public interface FileUploadListener extends EventListener {


    /**

     * This method gets called when a new file being uploaded.

     * The {@link BaseEvent#getSource()} is the newly created temporally file

     * @throws VetoException if the listener wishes the upload interrupted.

     */

    void fileUploaded(FileUploadEventData event) throws VetoException;

}
```

This feature is designed to post process any uploaded file e.g.: scan for viruses.

Version

The feature is available from Codebeamer version 9.5.0.

Dependencies

Please see [Listener API](../../codebeamer/developers_guide/4420193.html#wwID0EDPGFB "Listener API"), for the Java IDE and dependencies, required to develop and deploy a File Upload Listener.

Processing

If the listener finds any problem with the uploaded file:

â€¢ It should throw a com.intland.codebeamer.event.util.VetoException

â—¦ To interrupt the file uploading process.

â—¦ To delete the uploaded file immediately.

â—¦ The exception message will be shown to the user.

Example implementation

The event parameter contains the following information:

â€¢ user - The initiator who uploaded the file.

â€¢ source - The uploaded java.io.File.

``` Preformatted
import com.intland.codebeamer.event.FileUploadEventData
import com.intland.codebeamer.event.FileUploadListener
import com.intland.codebeamer.event.util.VetoException
import org.apache.log4j.Logger
import org.springframework.stereotype.Component

@Component
public class ExampleFileUploadListener implements FileUploadListener {
   private static final Logger logger = Logger.getLogger(ExampleFileUploadListener.class)

   @Override
   public void fileUploaded(FileUploadEventData event) throws VetoException {
      logger.info("File upload post processing")

      boolean postProcessingResult = doPostProcess(event)

      if(!postProcessingResult) {
          throw new VetoException("Custom error message")
      }
   }

   /**
    * Custom file post-processor implementation.
    * @param event - The event data.
    * @return - true if the file is accepted, else false.
   **/
   protected boolean doPostProcess(FileUploadEventData event) {
       // custom file post-processor code goes here.
   }
}
```

Was this helpful?
