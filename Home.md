# Start
To get started go through the following:
1. [Familiarize yourself with the LabelHub conventions](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Terms,-naming-and-other-conventions)
2. [Get a feel for the generic LabelHub XML format](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Generic-XML-file-information)
3. See each of the individual entitity types for information about fields etc. (latest [brandowner](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Entity:-BrandOwner), [material](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Entity:-Material), [lacquer/varnish](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Entity:-Lacquer), [die](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Entity:-Die) and [label](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Entity:-Label) )
4. See each of the individual commands(latest [imposition](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Entity:-Imposition))
4. Choose a way to transfer files to or from AWS S3:
    * Using the [LabelHub Transfer App](https://github.com/LabelHub/labelhub.integration.documentation/wiki/LabelHub-Transfer-App) (recommended)
    * Using powershell with AWS modules. We have a sample for inspiration on how to do this [here](https://github.com/LabelHub/labelhub.integration.documentation/blob/main/powershell/labelhub_sync.ps1).
    * Using WinSCP like with [this sample](https://github.com/LabelHub/labelhub.integration.documentation/tree/main/winscp). We no longer recommend this approach for new integrations.