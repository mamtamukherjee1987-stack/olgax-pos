# BUG: Product Image Upload Fails with HTTP 500 Internal Server Error

**Module:** Products – Add Product  
**Feature:** Product Image Upload  
**Bug Type:** Functional / API / Backend  
**Severity:** To be confirmed  
**Status:** Reproduced – Under Investigation

## 1. Bug Description

When attempting to upload a product image in the hosted Olgax POS application, the upload process appears to start, displaying a saving/loading message. However, after the saving process finishes, the image is not attached to the product and does not appear in the product profile.

The issue persists across different browsers and when testing the upload API independently through Postman.

## 2. Steps to Reproduce

1. Sign in to the hosted Olgax POS application as an admin.
2. Open **Products → Add Product**.
3. Navigate to the Product Image section.
4. Click **Upload Image**.
5. Select a supported JPG image file (19 KB).
6. Click Save.
7. Wait for the saving process to complete.
8. Open the saved product profile.
9. Observe that the product image is missing.

## 3. Expected Result

- The selected image should upload successfully.
- The image should be attached to the product.
- The uploaded image should appear in the product form and saved product profile.

## 4. Actual Result

- The application displays a saving/loading message.
- After saving, the product image is not attached to the product.
- The upload API returns **HTTP 500 – Internal Server Error**.
- The application displays the message:

  `Upload failed. Check your storage settings.`

## 5. Additional Testing Performed

To investigate whether the issue was related to the browser or image file size, I performed additional testing.

**Browser Testing:**
- Tested using Google Chrome.
- Tested using Microsoft Edge.
- Repeated the image upload using both browsers.
- The issue persisted.

**Image File Testing:**
- Used a JPG image.
- Reduced the image size to 19 KB.
- Retried the upload.
- The issue still occurred.

**API Testing Using Postman:**

I inspected the upload request through the browser's Developer Tools → Network tab and identified the following API endpoint.

| Property | Details |
|---|---|
| Endpoint | `/api/upload` |
| HTTP Method | POST |
| Request Format | multipart/form-data |
| Parameter Name | `file` |
| File Format | JPG |
| File Size | 19 KB |
| Response Status | 500 Internal Server Error |
| Response Body | Internal Server Error |

I recreated the upload request in Postman using the POST method and form-data with the key `file`.

**Result:** The API returned HTTP 500 Internal Server Error in Postman as well.

## 6. Evidence Collected

The following evidence was collected during testing:

1. Browser Network tab showing the upload request returning HTTP 500.
2. Upload API endpoint identified through Developer Tools.
3. Postman request configuration showing the multipart/form-data upload.
4. Postman response showing HTTP 500 Internal Server Error.
5. Product profile showing that the uploaded image was missing.

## 7. Conclusion

The product image upload issue was reproduced through both browser testing and independent API testing using Postman.

Changing browsers and reducing the image size to 19 KB did not resolve the issue.

The consistent HTTP 500 response suggests a possible server-side issue. The application's error message also points to storage configuration as an area for investigation.

Further investigation by the development team is required to identify the root cause and resolve the upload failure.

**Testing performed:** Manual Testing + API Testing (Postman)  
**Environment:** Hosted Olgax POS application
<img width="719" height="461" alt="{5E1C072A-2005-4C46-A3AA-76E947E185A3}" src="https://github.com/user-attachments/assets/3cc97953-f373-4351-bb00-92674f1bdb0e" />
<img width="955" height="171" alt="{721487D6-BC2F-4130-B406-A0D5F4444D1D}" src="https://github.com/user-attachments/assets/9ae2dbbf-ef9a-4101-8f09-856783c24787" />

