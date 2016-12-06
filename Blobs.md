Blobs are an abstraction around files. The `midgard_blob` class lets you interact with them. A blob always refers to an [attachment](Attachments), which is the database entry referring to a file in the filesystem (typically in the `var/blobs` folder in the project directory). 

Under Midgard 1, the blobdir was defined in the Apache VirtualHost config file.