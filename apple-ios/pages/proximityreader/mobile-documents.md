> Snapshot-pinned source payload for Apple iOS and iPadOS snapshot-fa66c05ab1f1; integrity is recorded in the provenance manifest.
> Canonical documentation: https://developer.apple.com/documentation/proximityreader/mobile-documents

# Mobile documents (Swift)

**Framework:** Proximity Reader  
**Kind:** API Collection

Read and verify mobile driver’s licenses and other identity documents with the Verifier API.

<a id="Overview"></a>

## Overview

To read a mobile document, create a [MobileDocumentReader](mobiledocumentreader.md) and call [prepare(using:)](mobiledocumentreader/prepare%28using_%29.md) to get a [MobileDocumentReaderSession](mobiledocumentreadersession.md). Build a request for the document type you need, such as [MobileDriversLicenseDisplayRequest](mobiledriverslicensedisplayrequest.md), and pass it to [requestDocument(\_:)](mobiledocumentreadersession/requestdocument%28__%29.md). Each document type offers a display request, a data request, and, where supported, a raw data request.

## Topics

### Essentials

- [Adopting the Verifier API in your iPhone app](adopting-the-verifier-api-in-your-iphone-app.md): Configure and test ID Verifier support in your app for reading mobile documents.
- [Generating reader tokens for the Verifier API](generating-reader-tokens-for-the-verifier-api.md): Configure your server to generate reader tokens to prepare a device for mobile document reading.
- [Checking IDs with the Verifier API](checking-ids-with-the-verifier-api.md): Read and verify mobile driver’s license, photo ID, and National ID information without any additional hardware.

### Configuring the reader

- [MobileDocumentReader](mobiledocumentreader.md): An object for configuring mobile document reading on the current device.
- [MobileDocumentReaderSession](mobiledocumentreadersession.md): The object you use to start reading a mobile document.

### Requesting a driver’s license

- [MobileDriversLicenseDisplayRequest](mobiledriverslicensedisplayrequest.md): A mobile driver’s license request that retrieves elements from the holder and displays the results onscreen for visual inspection.
- [MobileDriversLicenseDataRequest](mobiledriverslicensedatarequest.md): A mobile driver’s license request that retrieves elements from the holder and returns the validated document elements.
- [MobileDriversLicenseRawDataRequest](mobiledriverslicenserawdatarequest.md): A mobile driver’s license request which retrieves elements from the holder and returns the raw response data for processing.

### Requesting a national ID card

- [MobileNationalIDCardDisplayRequest](mobilenationalidcarddisplayrequest.md): A mobile national ID card request that retrieves elements from the holder and displays the results onscreen for visual inspection.
- [MobileNationalIDCardDataRequest](mobilenationalidcarddatarequest.md): A mobile national ID card request that retrieves elements from the holder and returns the validated document elements.
- [MobileNationalIDCardRawDataRequest](mobilenationalidcardrawdatarequest.md): A mobile national ID card request which retrieves elements from the holder and returns the raw response data for processing.

### Requesting a photo ID

- [MobilePhotoIDDataRequest](mobilephotoiddatarequest.md): A photo ID request that retrieves elements from the holder and returns the validated document elements.
- [MobilePhotoIDRawDataRequest](mobilephotoidrawdatarequest.md): A photo ID request which retrieves elements from the holder and returns the raw response data for processing.

### Requesting any document type

- [MobileDocumentRequest](mobiledocumentrequest.md): A type that represents a mobile document request.
- [MobileDocumentDisplayRequest](mobiledocumentdisplayrequest.md): A mobile document request that retrieves elements from the holder and displays the results onscreen for visual inspection.
- [MobileDocumentDataRequest](mobiledocumentdatarequest.md): A type that represents a mobile document data request.
- [MobileDocumentRawDataRequest](mobiledocumentrawdatarequest.md): A type that represents a mobile document raw data request.
- [MobileDocumentAnyOfDataRequest](mobiledocumentanyofdatarequest.md): A type that describes a data request for any mobile document from a group of requests.
- [MobileDocumentAnyOfRawDataRequest](mobiledocumentanyofrawdatarequest.md): A type that describes a raw data request for any mobile document from a group of requests.

### Reading the response

- [MobileDocumentDataResponse](mobiledocumentdataresponse.md): A type that represents a mobile document data response.
- [MobileDocumentHolderName](mobiledocumentholdername.md): A type that represents the mobile identity document holder’s name.

### Handling errors

- [MobileDocumentReaderError](mobiledocumentreadererror.md): An error type that indicates problems when preparing a mobile document reader session and performing document requests.

## See Also

### Mobile documents

- [MobileDocumentReader](mobiledocumentreader.md): An object for configuring mobile document reading on the current device.
- [MobileDocumentReaderSession](mobiledocumentreadersession.md): The object you use to start reading a mobile document.

# Mobile documents (Objective-C)

**Framework:** Proximity Reader  
**Kind:** API Collection

Read and verify mobile driver’s licenses and other identity documents with the Verifier API.

<a id="Overview"></a>

## Overview

To read a mobile document, create a [MobileDocumentReader](mobiledocumentreader.md) and call [prepare(using:)](mobiledocumentreader/prepare%28using_%29.md) to get a [MobileDocumentReaderSession](mobiledocumentreadersession.md). Build a request for the document type you need, such as [MobileDriversLicenseDisplayRequest](mobiledriverslicensedisplayrequest.md), and pass it to [requestDocument(\_:)](mobiledocumentreadersession/requestdocument%28__%29.md). Each document type offers a display request, a data request, and, where supported, a raw data request.

## Topics

### Essentials

- [Adopting the Verifier API in your iPhone app](adopting-the-verifier-api-in-your-iphone-app.md): Configure and test ID Verifier support in your app for reading mobile documents.
- [Generating reader tokens for the Verifier API](generating-reader-tokens-for-the-verifier-api.md): Configure your server to generate reader tokens to prepare a device for mobile document reading.
- [Checking IDs with the Verifier API](checking-ids-with-the-verifier-api.md): Read and verify mobile driver’s license, photo ID, and National ID information without any additional hardware.
