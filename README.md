# MedHirely API Documentation

*Technical Reference & Integration Guide Version: 1.0*


# **1. API Overview**

This API powers a healthcare shift marketplace that connects medical facilities with qualified healthcare workers. It provides endpoints for authentication, healthcare worker management, healthcare facility operations, administrative controls, shift management, credential verification, and payment settlement.

MedHirely API is split into four sections, each built for a specific type of user:



* Auth: this handles account creation, email verification and login. 
* Worker: this covers everything a healthcare worker needs such as setting up their profile, uploading credentials, searching and applying for shifts.
* Facility: This lets hospitals and clinics post shifts, review applicants, hire workers and confirm when a shift is done.
* Admin: this gives the internal team tools to verify credentials, settle payments and handle disputes.

This API follows REST principles and exchanges data in JSON format.


## **1.1 Base URL**

https://medhirely-backend.onrender.com/


## **2. Authorization Model**

The MedHirely API enforces a Role-Based Access Control (RBAC) across all protected endpoints. Every protected route is restricted according to the authenticated user’s role. A valid JWT does not grant unrestricted access to the API.

Attempting to access a route outside your permissions tied to a user’s role will result in “403 Forbidden” response.

For example:



* Workers cannot access facility endpoints 
* Facilities cannot access Admin endpoints
* Admin routes are restricted to administrative users.


## **3. Authentication**

Most endpoints require a valid JSON web Token (JWT). Include the token in the authorization header.

Authorization: Bearer  &lt;JWT_TOKEN>. The tokens are issued at login and expire after 24hours. 

**JWT Payload Structure**

The token payload contains the claims used by the authorization middleware to identify users and enforce role-based access control.

{ 

"id": "64b7f1a2c9e8d41234567890", 

"role": "Worker", 

"specialty": "Registered Nurse", 

"iat": 1718224200, 

"exp": 1718310600 

} 

**Claim Definitions**


<table>
  <tr>
   <td><strong>Claim</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>id
   </td>
   <td>String
   </td>
   <td>Unique MongoDB Objectid of the authenticated user.
   </td>
  </tr>
  <tr>
   <td>role
   </td>
   <td>String
   </td>
   <td>User role used for authorization. Allowed values: Worker, Facility, and Admin
   </td>
  </tr>
  <tr>
   <td>specialty
   </td>
   <td>String
   </td>
   <td>Present only in Worker tokens, used by the shift matching engine to identify the worker’s healthcare specialty.
   </td>
  </tr>
  <tr>
   <td>iat
   </td>
   <td>Number
   </td>
   <td>Unix timestamp indicating when the token was issued
   </td>
  </tr>
  <tr>
   <td>exp
   </td>
   <td>Number
   </td>
   <td>Unix timestamp indicating when the token expires. Tokens remain valid for 24 hours after issuance.
   </td>
  </tr>
</table>



# **4. Endpoints**


## **A. Register a New Account**

POST /api/auth/register

This creates a new user account and starts the email verification process. Upon successful submission, the system generates a secure verification token and sends a verification email to the user’s provided address. Worker accounts are assigned a “Pending” verification status. The user’s profile is created only after successful email verification.

**Note**: When the role is set to Worker, the specialty field allows for a free text input. This allows healthcare professionals to specify specialties not covered by the options, including entries submitted through the “others” field.

The provided specialty is in the JWT payload and used by the platform’s automated shift matching engine to identify relevant shift opportunities.

**Request Body**

{

 "firstName": "Ephraim", 

"lastName": "Ekojawe", 

"email": "ephraimehima@gmail.com", 

"password": "SecurePassword123!", 

"phoneNumber": "+2348012345678", 

"role": "Worker", 

"specialty": "Physiotherapist"

 }

 

**Request Field Description**


<table>
  <tr>
   <td>Field
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>firstName
   </td>
   <td>User’s first name. Required.
   </td>
  </tr>
  <tr>
   <td>lastName
   </td>
   <td>User’s last name. Required.
   </td>
  </tr>
  <tr>
   <td>email
   </td>
   <td>Unique email address. Used as the login identifier. Required
   </td>
  </tr>
  <tr>
   <td>password
   </td>
   <td>Minimum complexity password. It will be hashed before being stored. Required.
   </td>
  </tr>
  <tr>
   <td>phoneNumber
   </td>
   <td>Contact number in E.164 format. Required.
   </td>
  </tr>
  <tr>
   <td>role
   </td>
   <td>Account Type: Worker | Facility | Admin. Required
   </td>
  </tr>
  <tr>
   <td>specialty
   </td>
   <td>Required when the role is worker. Free text input supported.
   </td>
  </tr>
</table>



### **Success Response **

Status: 201 Created

{ 

"success": true, 

"message": "Registration successful! Please check your email inbox to verify your account." 

} 


## **B. Verify Email Address**

GET /api/auth/verify-email

This verifies a user’s email address using the verification token generated during registration. The token received and email address must match a pending verification request before the account can be activated. 

**Query Parameters**


<table>
  <tr>
   <td><strong>Parameters</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>token
   </td>
   <td>Yes
   </td>
   <td>The verification token from the email.
   </td>
  </tr>
  <tr>
   <td>email
   </td>
   <td>Yes
   </td>
   <td>The email address being verified.
   </td>
  </tr>
</table>


**Success Response**

{

 "success": true,

 "message": "Email address verified successfully. You may now log in." 

} 


## **C. Login**

POST /api/auth/login

This authenticates a user using their email address and password, then returns a signed JSON web Token (JWT). The returned token must be stored securely by the client and included in the “Authorization” header when accessing protected endpoints.

**Request Body**

{

“email”: "[ephraimehima@gmail.com](mailto:ephraimehima@gmail.com)",

“password”: “securepassword123!”

}

**Success Response**

{

 "success": true,

 "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", 

"user": {

 "id": "64b7f1a2c9e8d41234567890", 

"firstName": "Ephraim", 

"lastName": "Ehima", 

"role": "Worker", 

"isEmailVerified": true 

     }

 } 


## **D. Log Out**

POST /api/auth/logout

Terminates authenticated user’s session. This endpoint requires a valid JWT in the Authorization header. Upon successful logout, the user’s session is invalidated and the token can no longer be used to access protected resources. 

**Success Response**

{

 "success": true, 

"message": "Session terminated successfully."

 } 


# **4.1 Worker Endpoints**

This module contains endpoints available to authenticated users with the Worker role. It covers worker profile management, credential submission, availability configuration, shift discovery, application management, and shift completion workflows.


## **Profile & Credentials**

This endpoint is for maintaining worker profile information, uploading professional credentials, and monitoring verification status.


### **A. Update Worker Profile**

PUT /api/workers/profile

This updates the authenticated worker’s professional profile information,including biography and years of experience. The access is for workers only.

**Request Body**

{

  "bio": "Experienced therapist specializing in sports injury rehabilitation.",

  "experienceYears": 5

}


### **Success Response **

{

  "success": true,

  "data": {

    "id": "64b7f1a2...",

    "bio": "Experienced therapist specializing in sports injury rehabilitation.",

    "experienceYears": 5

  }

}


### **B. Upload Credentials**

PATCH /api/workers/profile/credentials

This uploads one or more professional credential documents for the authenticated worker. This endpoint accepts ‘multipart/form data’ requests. Uploaded files are stored using Cloudinary,and the resulting file URLs are associated with the worker’s certification records. 

**Form Data Fields**


<table>
  <tr>
   <td><strong>Field</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>Credentials
   </td>
   <td>File
   </td>
   <td>Yes
   </td>
   <td>One or more credential documents to upload
   </td>
  </tr>
  <tr>
   <td>certNames
   </td>
   <td>String
   </td>
   <td>No
   </td>
   <td>Custom certificate names corresponding to each uploaded file
   </td>
  </tr>
</table>


**Success Response**

{ 

"success": true, 

"message": "2 credentials uploaded and attached successfully!", 

"data": { 

"certifications": [ 

     { 

        "name": "BLS Certificate", 

        "documentUrl": "https://res.cloudinary.com/..." 

       }

     ] 

 } 

} 


### **C. Check Verification status**

Get /api/workers/verification-status

This returns the current credential verification status of the authenticated worker. Workers may only access restricted features after their credentials have been approved by an admin.

**Success Response** 

{

  "success": true,

  "verificationStatus": "Pending"

}

**Verification Status Values**


<table>
  <tr>
   <td><strong>Status</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>Pending
   </td>
   <td>Credentials have been submitted and are awaiting review
   </td>
  </tr>
  <tr>
   <td>Approved
   </td>
   <td>Credentials have been verified. The worker is eligible for shift assignments.
   </td>
  </tr>
  <tr>
   <td>Rejected
   </td>
   <td>Credentials failed review and must be corrected and resubmitted.
   </td>
  </tr>
</table>



### **D. Set Availability**

Post /api/workers/availability

This creates or updates the worker’s availability schedule. This information is used by the shift matching engine to display relevant shift opportunities.

**Request Body**

{

  "availability": [

    {

      "dayOfWeek": "Monday",

      "slots": [

        {

          "startTime": "08:00",

          "endTime": "16:00"

        }

      ]

    }

  ]

}

**Success Response**

{ 

"success": true, 

"message": "Availability rules synchronized successfully." 

} 


### **E. Browse Available Shifts**

Get /api/shifts

This returns a list of available shifts to the verified worker. Results can be filtered using query parameters to match specialties, locations, pay rates & dates.


### **Example Request**

GET /api/shifts?specialty=Physiotherapist&location=Lagos&minPay=50


### **Success Response — 200 OK**

{

  "success": true,

  "count": 1,

  "data": [

    {

      "_id": "64c9a3b4...",

      "requiredSpecialty": "Physiotherapist",

      "payRatePerHour": 60,

      "durationHours": 8,

      "status": "Open"

    }

  ]

}


### **F. Apply for a Shift**

POST /api/shifts/:id/apply

This submits an application for a particular shift.A new record is created and placed in the facility’s application queue for review. 

**Success Response**

{

  "success": true,

  "message": "Application submitted to facility queue."

}


### **G. Withdraw an Application**

DELETE /api/applications/:id 

This withdraws a previously submitted application. Approved applications cannot be withdrawn.

**Success Response**

{

  "success": true,

  "message": "Application withdrawn successfully."

}


### **H. View Application History**

GET /api/workers/applications

This returns all the applications submitted by the authenticated worker. Each application includes its current review status and shift information.

**Application Status Values**


<table>
  <tr>
   <td><strong>Status</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>Pending
   </td>
   <td>Application is awaiting facility review.
   </td>
  </tr>
  <tr>
   <td>Approved
   </td>
   <td>Application has been accepted by the facility.
   </td>
  </tr>
  <tr>
   <td>Rejected
   </td>
   <td>Application was not selected for the shift.
   </td>
  </tr>
</table>


**Success Response**

{

  "success": true,

  "count": 5,

  "data": [

    {

      "applicationId": "64d1...",

      "status": "Pending"

    }

  ]

}


### **I. Mark Shift as Complete**

PATCH /api/shifts/:id/complete

This signals that a worker has completed the assigned shift. The completion will remain pending until the facility confirms the completion. Once it has been marked by both parties, the shift becomes eligible for payout processing by the admin.

**Success Response**

{

  "success": true,

  "message": "Shift marked as complete and awaiting facility confirmation."

}


## **4.2 Facility Endpoints**

These endpoints are available to verified facilities. This module covers facility profile management, shift creation, applicant review, hiring decisions and shift completion confirmation.


### **A. Update Facility Profile**

PUT /api/facilities/profile

This updates the verified facility profile. The specific fields available for update are the organization’s address information, contact details, and other metadata.

**Success Response**

{

  "success": true,

  "data": {

    "id": "64b7f1a2c9e8d41234567890"

  }

}


### **B. Post a New Shift **

POST /api/facility/shifts

This creates a new shift and makes it available for eligible healthcare workers to discover and apply for.

**Request Body**

{

  "requiredSpecialty": "Physiotherapist",

  "dateTime": "2026-07-15T08:00:00.000Z",

  "durationHours": 8,

  "payRatePerHour": 50

}

**Request Field**


<table>
  <tr>
   <td><strong>Field</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>requiredSpecialty
   </td>
   <td>Healthcare specialty required for the shift.
   </td>
  </tr>
  <tr>
   <td>dateTime
   </td>
   <td>Scheduled start date and time for the shift.
   </td>
  </tr>
  <tr>
   <td>durationHours
   </td>
   <td>Total shift duration in hours.
   </td>
  </tr>
  <tr>
   <td>payRatePerHour
   </td>
   <td>Hourly compensation offered for the shift.
   </td>
  </tr>
</table>


**Success Response**

{

 "success": true, 

"message": "Shift created successfully.", 

"data": { 

     "status": "Open" 

    } 

} 


### **C. Edit or Cancel a Shift**

PUT /api/facility/shifts/:id 

This allows the facility to update the details of an existing shift. Facilities can change details like; specialty requirements, duration or compensation. This can be done provided that the shift has not yet been assigned to a worker. Attempting to update an assigned shift returns  a 403 Forbidden response. 

**Success Response**

{

  "success": true,

  "message": "Shift updated successfully."

}


### **D. Cancel a Shift**

DELETE /api/facility/shifts/:id 

This removes an existing shift from the marketplace. 

**Success Response**

{

  "success": true,

  "message": "Shift cancelled successfully."

}


### **E. Review Applicants**

GET /api/facility/shifts/:id/applicants

This returns all applications submitted for a specified shift. Each applicant record includes everything the facility needs to know. 

**Success Response**

{

  "success": true,

  "count": 3,

  "data": [

    {

      "workerId": "64b7f1a2...",

      "applicationStatus": "Pending"

    }

  ]

}


### **F. Review Worker’s Profile**

GET /api/facility/workers/ :id

This returns the complete profile of a healthcare worker. The response includes professional information such as certifications, specialty, years of experience, biography, credential verification status and availability. 


### **H. Hire an Applicant **

PATCH /api/facility/applications/ :id/hiring-decisions

This approves an applicant and assigns them a shift. The shift status changes to Assigned, and all remaining applications are automatically rejected.

**Success Response**

{

  "success": true,

  "message": "Applicant approved and shift assigned successfully."

}


### **I. Confirm Shift Completion**

PATCH /api/facility/shifts/:id/confirm 

This confirms that an assigned shift has been successfully completed. This serves as a facility side completion and works together with the worker’s confirmation.

**Success Response**

{

 "success": true, 

"message": "Shift completion confirmed successfully." 

} 


## **4.3 Admin Control Endpoints**

These endpoints are for users with admin roles. This module covers credential verification, dispute management, and payout settlement. 

**A. Credential Verification**

GET /api/admin/verification-queue

This returns all workers whose credentials are awaiting review. Only workers whose account status is showing pending are included in the queue. Each record contains profile information, uploaded certifications and supporting documentation required for administrative review.

**Success Response**

Returns all pending worker verification requests.


### **B. Approve or Reject Worker Credentials**

PATCH /api/admin/workers/:id/status

This updates a worker’s credential verification status. Administrators may approve or reject a submitted credential after reviewing the documents.

**Request Body**

{

  "status": "Approved"

}

**Request Fields**


<table>
  <tr>
   <td><strong>Field</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>status
   </td>
   <td>New verification status. Allowed values are; Approved, Rejected
   </td>
  </tr>
</table>


**Success Response**

{

  "success": true,

  "message": "Worker verification status updated successfully."

}


### **C. View Dispute**

GET /api/admin/disputes

This returns active disputes under review. The dispute queue contains shifts whose status has been marked Disputed and require admin intervention. 


### **D. Resolve a Dispute**

PATCH /api/admin/disputes/:id/resolve 

This resolves a disputed shift and returns it to an agreeable state.

**Success Response**

{ 

"success": true, 

"message": "Dispute resolved successfully." 

} 


### **E. Payment Settlement**

POST /api/admin/shifts/:shiftid/payout

This executes the platform’s escrow settlement engine and distributes funds according to the platform commission model. This is executed within an ACID compliant database transaction to guarantee financial consistency.

**Settlement Logic**

The settlement engine calculates payout allocation using the 10% commission charged to worker’s earnings. 

The facility wallet is debited by the total payout amount and the worker wallet is credited 90% of the payout, Platform corporate wallet is credited with the 10% commission fee. 

The shift status is updated to complete.

**Success Response**

{

  "success": true,

  "message": "Mock payment engine executed successfully. Funds split and balanced.",

  "data": {

    "totalEscrowAmount": 400,

    "platformCommission": 40,

    "workerNetEarnings": 360

  }

}

Payout settlement cannot be reversed after successful execution. Administrators should verify the following before triggering settlement:



* The worker has confirmed shift completion
* The facility has confirmed shift completion
* Any disputes have been resolved.


## **5. Error Handling and Status Codes**

All API errors return a standard response to ensure consistent error handling across the platform. 

Error Response

{

 "success": false, 

"message": "Explicit description of the error condition encountered." 

} 

**HTTP Status Code**


<table>
  <tr>
   <td><strong>Status Code</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Context</strong>
   </td>
   <td><strong>Standard Message</strong>
   </td>
  </tr>
  <tr>
   <td>200
   </td>
   <td>OK
   </td>
   <td>Request processed successfully
   </td>
   <td>Varies by endpoint. 
   </td>
  </tr>
  <tr>
   <td>201
   </td>
   <td>Created
   </td>
   <td>Resource created successfully
   </td>
   <td>Returned when creating resources such as user registrations, shift applications, and new shifts. 
   </td>
  </tr>
  <tr>
   <td>400
   </td>
   <td>Bad Request
   </td>
   <td>Request payload is missing required fields or contains invalid data.
   </td>
   <td>Validation Error: [Field Name] is required or malformed. 
   </td>
  </tr>
  <tr>
   <td>401
   </td>
   <td>Unauthorized
   </td>
   <td>Authentication token is missing, expired or invalid.
   </td>
   <td>Unauthorized: Invalid or expired security token provided. 
   </td>
  </tr>
  <tr>
   <td>403
   </td>
   <td>Forbidden
   </td>
   <td>User is authenticated but lacks the required role permissions
   </td>
   <td>Forbidden: You do not have permission to perform this action. 
   </td>
  </tr>
  <tr>
   <td>404
   </td>
   <td>Not Found
   </td>
   <td>Requested resource does not exist
   </td>
   <td>Resource Error: Requested entity could not be found. 
   </td>
  </tr>
  <tr>
   <td>500
   </td>
   <td>Internal Server Error
   </td>
   <td>Unexpected application failure or database issue.
   </td>
   <td>Internal Server Error: An unexpected error occurred on our systems. 
   </td>
  </tr>
</table>



## **6. Platform Architecture**

The platform follows a role-driven workflow that connects Workers, Facilities, and Administrators throughout the staffing lifecycle.


## System Workflow

Register Account

        │

        ▼

Verify Email

        │

        ▼

Worker: Upload Credentials + Set Availability

Facility: Create Shift

        │

        ▼

Admin: Review Credentials

        │

        ▼

Worker: Browse and Apply for Shifts

        │

        ▼

Facility: Review Applicants

        │

        ▼

Facility: Hire Worker

        │

        ▼

Shift Assigned

Escrow Locked

        │

        ▼

Worker Confirms Completion

Facility Confirms Completion

        │

        ▼

Admin Executes Payout Settlement

        │

        ├──► Worker Wallet (90%)

        │

        └──► Platform Wallet (10%)

**Lifecycle Overview**


### 1. User Onboarding



* Users register an account.
* Verification emails are dispatched automatically.
* Accounts become active after successful email verification.


### 2. Worker Verification



* Workers upload professional credentials.
* Administrators review submitted documentation.
* Verification status is updated to Approved or Rejected.


### 3. Shift Marketplace



* Facilities create and publish shifts.
* Workers browse and apply for opportunities.
* Facilities review applicants and select a candidate.


### 4. Assignment & Escrow



* The selected applicant is assigned to the shift.
* Shift status changes from Open to Assigned.
* The shift's total payout value is locked as an escrow commitment.


### 5. Completion Workflow



* Workers submit a completion signal.
* Facilities confirm completion.
* Disputes may be raised before settlement if necessary.


### 6. Settlement & Distribution



* Administrators execute the payout engine.
* Worker wallets receive 90% of the payout.
* Platform wallets receive the 10% commission fee.
* Shift status is permanently updated to `Completed`.


## **7. Core Database Schema**

MedHirely uses MongoDB as its data store. The database design is centered around four core collections that support authentication, workforce management, shift allocation, application tracking and payment settlement. 

Below are the primary entities and their relationships within the system.


## **7.1 Users Collection**

The Users collection serves as the platform's unified identity store.

All platform participants: Workers, Facilities, and Administrators are stored within a single collection and differentiated through the role field. Worker-specific attributes are conditionally populated when the user's role is set to Worker.


### **Primary Fields**


<table>
  <tr>
   <td><strong>Field</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>     Constraints</strong>
   </td>
  </tr>
  <tr>
   <td>_id
   </td>
   <td>ObjectId
   </td>
   <td>   Auto-generated
   </td>
  </tr>
  <tr>
   <td>email
   </td>
   <td>String
   </td>
   <td>   Required, Unique
   </td>
  </tr>
  <tr>
   <td>password
   </td>
   <td>String
   </td>
   <td>   Required (hashed before      storage)
   </td>
  </tr>
  <tr>
   <td>role
   </td>
   <td>String
   </td>
   <td>   Enum: Worker, Facility, Admin
   </td>
  </tr>
  <tr>
   <td>isEmailVerified
   </td>
   <td>Boolean
   </td>
   <td>   Default: false
   </td>
  </tr>
</table>



### **Worker-Specific Fields**


<table>
  <tr>
   <td>Field
   </td>
   <td>Type
   </td>
   <td>Constraints
   </td>
  </tr>
  <tr>
   <td>firstName
   </td>
   <td>String
   </td>
   <td>Required
   </td>
  </tr>
  <tr>
   <td>lastName
   </td>
   <td>String
   </td>
   <td>Required
   </td>
  </tr>
  <tr>
   <td>phoneNumber
   </td>
   <td>String
   </td>
   <td>Required
   </td>
  </tr>
  <tr>
   <td>specialty
   </td>
   <td>String
   </td>
   <td>Healthcare specialty
   </td>
  </tr>
  <tr>
   <td>experienceYears
   </td>
   <td>Number
   </td>
   <td>Default: 0
   </td>
  </tr>
  <tr>
   <td>bio
   </td>
   <td>String
   </td>
   <td>Maximum 500 characters
   </td>
  </tr>
  <tr>
   <td>verificationStatus
   </td>
   <td>String
   </td>
   <td>Pending, Approved, Rejected
   </td>
  </tr>
  <tr>
   <td>certifications
   </td>
   <td>Array
   </td>
   <td>Credential records
   </td>
  </tr>
  <tr>
   <td>availability
   </td>
   <td>Array
   </td>
   <td>Weekly availability schedule
   </td>
  </tr>
</table>



## **7.2 Shifts Collection**

The Shifts collection stores all healthcare staffing opportunities published by facilities.

Each record represents a single shift and tracks its assignment, completion, dispute, and payout status throughout its lifecycle.


### **Fields**


<table>
  <tr>
   <td><strong>Field</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Constraints</strong>
   </td>
  </tr>
  <tr>
   <td>_id
   </td>
   <td>ObjectId
   </td>
   <td>Auto-generated
   </td>
  </tr>
  <tr>
   <td>facilityId
   </td>
   <td>ObjectId
   </td>
   <td>Reference to User
   </td>
  </tr>
  <tr>
   <td>assignedWorkerId
   </td>
   <td>ObjectId
   </td>
   <td>Reference to User
   </td>
  </tr>
  <tr>
   <td>requiredSpecialty
   </td>
   <td>String
   </td>
   <td>Required
   </td>
  </tr>
  <tr>
   <td>dateTime
   </td>
   <td>Date
   </td>
   <td>Required
   </td>
  </tr>
  <tr>
   <td>salary
   </td>
   <td>Number
   </td>
   <td>Required
   </td>
  </tr>
  <tr>
   <td>commissionAmount
   </td>
   <td>Number
   </td>
   <td>Calculated at settlement
   </td>
  </tr>
  <tr>
   <td>workerNetEarnings
   </td>
   <td>Number
   </td>
   <td>Calculated at settlement
   </td>
  </tr>
  <tr>
   <td>status
   </td>
   <td>String
   </td>
   <td>Open, Assigned, Completed, Disputed
   </td>
  </tr>
</table>



### **Lifecycle States**


<table>
  <tr>
   <td><strong>Status</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>Open
   </td>
   <td>Available for worker applications
   </td>
  </tr>
  <tr>
   <td>Assigned
   </td>
   <td>Worker selected; escrow commitment locked
   </td>
  </tr>
  <tr>
   <td>Completed
   </td>
   <td>Settlement finalized and payout distributed
   </td>
  </tr>
  <tr>
   <td>Disputed
   </td>
   <td>Administrative review required before settlement
   </td>
  </tr>
</table>


The Shifts collection acts as the central marketplace entity and drives:



* Shift discovery
* Worker applications
* Hiring decisions
* Escrow calculations
* Payment settlement


## **7.3 Applications Collection**

The Applications collection stores worker submissions for open shifts.

Each application links a worker to a shift and tracks the facility's hiring decision.


### **Fields**


<table>
  <tr>
   <td>Field
   </td>
   <td>Type
   </td>
   <td>Constraints
   </td>
  </tr>
  <tr>
   <td>_id
   </td>
   <td>ObjectId
   </td>
   <td>Auto-generated
   </td>
  </tr>
  <tr>
   <td>shiftId
   </td>
   <td>ObjectId
   </td>
   <td>Reference to Shift
   </td>
  </tr>
  <tr>
   <td>workerId
   </td>
   <td>ObjectId
   </td>
   <td>Reference to User
   </td>
  </tr>
  <tr>
   <td>status
   </td>
   <td>String
   </td>
   <td>Pending, Approved, Rejected
   </td>
  </tr>
  <tr>
   <td>appliedAt
   </td>
   <td>Date
   </td>
   <td>Default: Date.now
   </td>
  </tr>
</table>



### **Database Constraint**

Compound Index:

(shiftId + workerId)

This constraint prevents duplicate applications from the same worker for the same shift.

The Applications collection supports:



* Worker application tracking
* Facility hiring workflows
* Application history reporting
* Assignment decisions

**7.4 Wallets Collection**

The Wallets collection tracks all financial activity within the platform.

Each user maintains a dedicated wallet record. The platform also maintains a corporate wallet used to collect commission revenue.


### **Fields**


<table>
  <tr>
   <td>Field
   </td>
   <td>Type
   </td>
   <td>Constraints
   </td>
  </tr>
  <tr>
   <td>_id
   </td>
   <td>ObjectId
   </td>
   <td>Auto-generated
   </td>
  </tr>
  <tr>
   <td>userId
   </td>
   <td>ObjectId
   </td>
   <td>Unique User Reference
   </td>
  </tr>
  <tr>
   <td>isPlatformCorporateWallet
   </td>
   <td>Boolean
   </td>
   <td>Default: false
   </td>
  </tr>
  <tr>
   <td>balance
   </td>
   <td>Number
   </td>
   <td>Default: 0
   </td>
  </tr>
</table>



### **Transaction Ledger Fields**


<table>
  <tr>
   <td>Field
   </td>
   <td>Type
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>shiftId
   </td>
   <td>ObjectId
   </td>
   <td>Related shift
   </td>
  </tr>
  <tr>
   <td>type
   </td>
   <td>String
   </td>
   <td>Transaction category
   </td>
  </tr>
  <tr>
   <td>amount
   </td>
   <td>Number
   </td>
   <td>Transaction amount
   </td>
  </tr>
  <tr>
   <td>description
   </td>
   <td>String
   </td>
   <td>Transaction explanation
   </td>
  </tr>
  <tr>
   <td>createdAt
   </td>
   <td>Date
   </td>
   <td>Timestamp
   </td>
  </tr>
</table>



### **Transaction Types**



* Deposit
* Escrow_Lock
* Payout_Receive
* Commission_Deduction
* Refund


# **8. Integration Best Practices**

The following recommendations are intended to help client applications integrate securely and reliably with the MedHirely API.

**8.1 Authentication Flow**

JWT tokens are required for all protected endpoints and should be handled securely throughout the application lifecycle.


### **Recommendations**



* Store JWTs using **httpOnly cookies** or secure in-memory storage.
* Avoid storing tokens in **localStorage** to reduce exposure to XSS attacks.
* Re-authenticate users before the 24-hour token expiry window when possible.
* Immediately clear stored credentials when a 401 Unauthorized response is received.
* Redirect users to the login screen after authentication failure.


### **Security Note**

All protected requests must include the authorization header in the following format:

Authorization: Bearer &lt;JWT_TOKEN>


## **8.2 File Uploads**

Worker credential submissions require multipart file uploads.


### **Recommendations**



* Use Content-Type: multipart/form-data for all credential uploads.
* Do not send files using application/json.
* Ensure the number of certNames matches the number of uploaded files.
* Validate file types and sizes on the client before submission.


### **Cloudinary Storage**

Uploaded credentials are stored through Cloudinary and returned as secure URLs.

Applications should persist these URLs as part of the worker's certification records.


## **8.3 Shift Lifecycle State Machine**

The platform enforces strict shift state transitions. Attempting to move a shift to an invalid state or skipping a required transition may result in a validation error.


### **Valid Lifecycle Flow**

Open

 └──► Assigned

         │

         ├──► Completed

         │

         └──► Disputed

                  │

                  └──► Completed


### **State Definitions**


<table>
  <tr>
   <td><strong>State</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>Open
   </td>
   <td>Shift is available for applications.
   </td>
  </tr>
  <tr>
   <td>Assigned
   </td>
   <td>A worker has been selected and the escrow is locked.
   </td>
  </tr>
  <tr>
   <td>Disputed
   </td>
   <td>An issue has been raised and requires administrative review.
   </td>
  </tr>
  <tr>
   <td>Completed
   </td>
   <td>Settlement has been processed and the shift is closed.
   </td>
  </tr>
</table>



## **8.4 Payout Settlement Prerequisites**

Before executing the settlement engine, verify that all required workflow conditions have been satisfied.


### **Required Conditions**

1. Worker has submitted a completion signal:

PATCH /api/shifts/:id/complete

2. Facility has confirmed completion:

PATCH /api/facility/shifts/:id/confirm

3. Shift status is not Disputed.


### **Important**

Failure to satisfy these requirements may result in:



* 400 Bad Request responses
* Settlement rejection
* Inconsistent financial records

Always validate shift status before triggering settlement.


## **9. Notifications**

The platform uses Brevo to deliver transactional emails for key workflow events.


### **Notification Events**


<table>
  <tr>
   <td><strong>Event</strong>
   </td>
   <td><strong>Trigger Endpoint</strong>
   </td>
  </tr>
  <tr>
   <td>New Registration
   </td>
   <td>POST /api/auth/register
   </td>
  </tr>
  <tr>
   <td>Email Verification Dispatch
   </td>
   <td>POST /api/auth/register
   </td>
  </tr>
  <tr>
   <td>Credential Status Update
   </td>
   <td>PATCH /api/admin/workers/:id/status
   </td>
  </tr>
</table>



### **Notification Purpose**

These notifications provide users with important account updates, onboarding instructions, and credential review outcomes.

                             **                      MedHirely**

**                           Healthcare Workforce Marketplace Platform**

Overview

MedHirely is a healthcare workforce marketplace that connects qualified healthcare professionals with healthcare facilities seeking temporary staffing solutions.

The platform simplifies the process of sourcing, hiring, managing, and compensating healthcare workers for short-term shifts while ensuring compliance, transparency, and accountability.

Think of MedHirely as an "Uber for Healthcare Staffing" where healthcare facilities can post available shifts and verified healthcare professionals can apply, get hired, complete assignments, and receive payment securely.

Core Features

MedHirely provides an end-to-end staffing workflow that includes:

- Healthcare worker registration and verification

- Facility onboarding

- Shift posting and management

- Shift applications

- Hiring and assignment management

- Shift completion tracking

- Escrow-based payment processing

- Ratings and reviews

- Notifications and email alerts

- Administrative oversight and dispute resolution

User Roles

1. Healthcare Workers

Healthcare professionals seeking temporary work opportunities.

Examples

- Registered Nurses

- Doctors

- Pharmacists

- Medical Laboratory Scientists

- Allied Health Professionals

Capabilities

- Register an account

- Upload licenses and credentials

- Complete professional profile

- Set availability

- Browse available shifts

- Apply for shifts

- Confirm shift completion

- Receive payments

- Rate healthcare facilities

2. Healthcare Facilities

Organizations seeking qualified healthcare professionals.

Examples

- Hospitals

- Clinics

- Diagnostic Centers

- Medical Laboratories

Capabilities

- Register facility account

- Complete facility profile

- Post shifts

- Manage shifts

- Review applicants

- Hire workers

- Confirm shift completion

- Submit reviews

3. Administrators

Platform managers responsible for operational oversight.

Responsibilities

- Verify healthcare worker credentials

- Review uploaded documents

- Manage disputes

- Monitor platform activity

- Trigger payment releases

- Manage user accounts

- Enforce platform policies

Platform Workflow

Step 1: Worker Registration

Healthcare workers create accounts and submit professional credentials.

Required Documents

- Professional License

- Certifications

- Identification Documents

- Additional Verification Documents

Verification Process

1. Worker uploads credentials.

2. Account status becomes Pending Verification.

3. Administrator reviews submissions.

4. Account is approved or rejected.

---

Step 2: Facility Posts a Shift

Healthcare facilities create staffing requests.

Example Shift

Field| Value

Position| Registered Nurse

Date| June 15

Time| 8:00 AM – 4:00 PM

Compensation| $120

Once published, the shift becomes visible to eligible healthcare workers.

---

Step 3: Worker Applications

Qualified professionals can:

- View shift details

- Review requirements

- Apply instantly

Each application is stored and made available to the facility for review.

---

Step 4: Worker Selection

The facility reviews submitted applications and selects a preferred candidate.

Outcomes

Selected Applicant:

- Shift status changes to Assigned

- Worker receives notification

Other Applicants:

- Application status changes to Rejected

---

Step 5: Shift Completion

The assigned worker attends and completes the shift.

Completion Confirmation

Worker confirms:

«I completed this shift.»

Facility confirms:

«The worker completed this shift successfully.»

---

Step 6: Payment Release

Funds are held securely in escrow.

After completion confirmation:

1. Escrow is unlocked.

2. Platform commission is deducted.

3. Remaining balance is transferred to the worker.

Example

Description| Amount

Shift Value| $100

Platform Commission (10%)| $10

Worker Earnings| $90

---

System Architecture

Backend Stack

Runtime

- Node.js

Framework

- Express.js

Database

- MongoDB

Authentication

- JSON Web Tokens (JWT)

File Storage

- Cloudinary

Email Service

- Brevo

Architecture Style

- REST API

---

Authentication

MedHirely uses JWT-based authentication.

Login Flow

1. User submits credentials.

2. System validates credentials.

3. JWT token is generated.

4. Token is returned to the client.

Authorization Header

Authorization: Bearer &lt;TOKEN>

Token Expiration

- 24 Hours

Users must authenticate again after token expiration.

---

Database Design

Users Collection

Stores all platform users.

Fields

{

  "email": "",

  "password": "",

  "role": "",

  "verificationStatus": "",

  "specialty": "",

  "experience": ""

}

Supported Roles

- Worker

- Facility

- Admin

---

Shifts Collection

Stores all shift records.

Fields

{

  "facilityId": "",

  "workerId": "",

  "salary": "",

  "status": ""

}

Shift Statuses

- Open

- Assigned

- Completed

- Disputed

---

Applications Collection

Created whenever a worker applies for a shift.

Fields

{

  "workerId": "",

  "shiftId": "",

  "status": ""

}

Application Statuses

- Pending

- Approved

- Rejected

---

Wallets Collection

Manages all financial transactions.

Features

- User wallets

- Platform wallet

- Escrow balances

- Transaction history

Transaction Types

- Deposit

- Escrow Lock

- Payout

- Refund

- Commission Deduction

---

API Structure

All endpoints are prefixed with:

/api

---

Authentication Endpoints

Register

POST /api/auth/register

Login

POST /api/auth/login

---

Worker Endpoints

Update Profile

PUT /api/workers/profile

Upload Credentials

POST /api/workers/credentials

Browse Shifts

GET /api/shifts

Apply for Shift

POST /api/applications

---

Facility Endpoints

Create Shift

POST /api/shifts

Edit Shift

PUT /api/shifts/:id

View Applicants

GET /api/shifts/:id/applicants

Hire Worker

POST /api/shifts/:id/hire

---

Admin Endpoints

Verify Workers

POST /api/admin/verify-worker

Manage Disputes

POST /api/admin/disputes

Release Payments

POST /api/admin/payouts

---

Payment Processing

MedHirely uses transactional payment processing to ensure financial integrity.

Rules

- All payment actions execute as a single transaction.

- Partial transactions are not permitted.

- Failed operations trigger automatic rollback.

Benefits

- Prevents lost funds

- Prevents duplicate payments

- Prevents inconsistent balances

---

Backend Modules

Authentication Module

- Registration

- Login

- JWT Authentication

User Module

- Workers

- Facilities

- Admins

Verification Module

- Credential Uploads

- Verification Workflow

Shift Module

- Create Shifts

- Update Shifts

- Browse Shifts

Application Module

- Apply for Shift

- Approve Application

- Reject Application

Wallet Module

- Escrow Management

- Payments

- Transactions

Notification Module

- Email Notifications

- System Alerts

Review Module

- Worker Ratings

- Facility Ratings

---

Success Criteria

Healthcare Worker Journey

A healthcare worker should be able to:

1. Register

2. Get verified

3. Find available shifts

4. Apply for shifts

5. Get hired

6. Complete shifts

7. Receive payment

---

Healthcare Facility Journey

A healthcare facility should be able to:

1. Create an account

2. Post a shift

3. Receive applications

4. Hire a worker

5. Confirm shift completion

6. Release payment

---

Conclusion

MedHirely provides a secure, scalable, and transparent healthcare staffing marketplace that streamlines workforce management for healthcare facilities while creating flexible earning opportunities for healthcare professionals.

The platform ensures trust through credential verification, escrow-based payments, shift tracking, ratings, and administrative oversight, delivering a complete staffing lifecycle solution.
