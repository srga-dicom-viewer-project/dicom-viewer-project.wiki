# Branches
There are multiple branches in which different technologies are used. The branches are ordered from oldest to newest in this list.

## [main](https://github.com/srga-dicom-viewer-project/dicom-viewer-project/tree/main)
The `main` branch uses [Cornerstone](https://github.com/cornerstonejs/react-cornerstone-viewport) as the viewer. Users can upload zips of DICOMs or individual DICOMs to the viewer and upload them. They will be uploaded to the connected AWS bucket by the server part of the application. Brightness/ contrast is left click, pan is middle click, zoom is right click, and use scroll or click on the files to go through them.

## [leadtools](https://github.com/srga-dicom-viewer-project/dicom-viewer-project/tree/leadtools)
The `leadtools` branch uses [LeadTools](https://www.leadtools.com/sdk/medical/medical-viewer) as the viewer. It has the same features as the main branch. This branch when uploading files converts them from DICOM to `png` for LeadTools. Brightness/ contrast is left click, zoom is middle click, pan is right click, and use scroll or click on the files to go through them.

## [vtk](https://github.com/srga-dicom-viewer-project/dicom-viewer-project/tree/vtk)
The `vtk` branch uses [VTK](https://github.com/OHIF/react-vtkjs-viewport) as the viewer. This is the messiest repository and does not work. We attempted to display DICOMs in 3D but, we were unsuccessful because nothing would end up rendering.

## [combined](https://github.com/srga-dicom-viewer-project/dicom-viewer-project/tree/combined)
The `combined` branch uses both viewers from the `leadtools` and `main` branches. You can choose between using either technology on the login page. This branch is the newest and the best.

# General File Structure
In `client` is where all the React and front-end application is. In this part of the repository the login, viewer, and uploaded is. The file structure matches the URL path meaning that in `client/src/viewer` is at `%url%/viewer` and `client/src/login` is at `%url%/login`.

In `server` is where all the express and back-end application is. Uploading to AWS and converting the image to png is done here.

# Notes
* The current login uses a stored username and password in the `.env`
* All parts of the server use the path `/api/...` 
* Some of the variables are prefixed with `REACT_APP` and that's because its required in order to use .env variables in React
* This app does not use proper authentication, it just sets a cookie to true or false to login
* The way LeadTools is implemented in React is bad since LeadTools doesn't really fit React it is more like something just for JavaScript
  * [This](https://www.leadtools.com/help/sdk/v22/dh/javascript/cm/namespace.html) is the part of the LeadTools SDK that was referenced when making it
* LeadTools cannot take a DICOM file, instead the DICOM file has to be converted to a `png` in order for LeadTools to display it and the image information needs to be put through LeadTools so that it can understand it
  * This is because LeadTools is meant to work with a web service, but we did not set one up so our implementation is a bit weird 
* The branches that use Cornerstone need the `--force` flag for installing and adding packages because there is a conflict with `react-cornerstone-viewport`
* If the build ever hands try adding a `--no-source-maps` flag
* Parcel is used for compiling

# .env Explained
#### `REACT_APP_VALID_EMAIL`
This is the email that is used to sign into the app. This is used in `Login.js`

#### `REACT_APP_VALID_PASSWORD`
This is the password that is used to sign into the app. This is used in `Login.js`

#### `REACT_APP_API_PORT`
This is the port that the server runs on and that the client uses whenever calling the API. This is used in `server/index.js`

#### `AWS_ACCESS_KEY_ID`
This is your access key id from AWS found in IAM and is used to upload to AWS S3. This is used in `server/route.js`

#### `AWS_ACCESS_ACCESS_KEY`
This is your secret access key from AWS found in IAM and is used to upload to AWS S3. This is used in `server/route.js`

#### `AWS_BUCKET_NAME`
This is your bucket name from AWS found in S3 and is used to upload to it. This is used in `server/route.js`

#### `REACT_APP_LEADTOOLS_LICENSE`
This is only used in the `leadtools` and `combined` branches. This is your LeadTools License file found in `LICENSE.lic` from your license download. [Here](https://www.leadtools.com/help/sdk/v22/mapping/obtaining-a-license.html) you can read about obtaining a license. This should be one string without any new line characters here is an example of what it should look like (don't fill this out and use it, instead use a text editor to open the `LICENSE.lic` file and remove all the new line characters, that should get it into the right format): 
```
REACT_APP_LEADTOOLS_LICENSE="[Info] Description = License file for LEADTOOLS SDK Javascript License Evaluation License [Expiration] Expiry Date = XX/XX/20XX [Customer] Company = XXXXX Application = EvalApp LEADContact = sales@leadtools.com UserContact = XXXX@XXXX.XXX [Product] Version = 22.0 PurchaseDate = X/XX/XXXX Product1 = EVAL220 [Unlocks] Basic App Store [Domain Locks] Lock = (default) [JSLicense] License = {"ver":"3.0","code":"XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"}"
```

#### `REACT_APP_LEADTOOLS_DEVELOPER_KEY`
This is only used in the `leadtools` and `combined` branches. This is your LeadTools developer key found in `license.lic.key` from your license download. Above you can see instructions for how to obtain a LeadTools license. It should just be the contents of the file.
