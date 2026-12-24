My Therapy Bay
Patient-facing physical and occupational therapy check-in • Break the Code, Fall 2026

Open the app · Source code
Reviewer launch instructions
Use synthetic data only. Use a modern browser with JavaScript and session storage enabled. No installation, API key, real patient account or separate launcher setup is needed.
1. Open https://lamiaomar95.github.io/FHIR/ in a fresh browser tab. If a previous session is open, choose Sign out first.
2. Select Sign in. [launch.html](launch.html) starts a patient standalone launch against the SMART Health IT R4 sandbox. Leave the preset configuration unchanged.
3. On Patient Login, choose a synthetic patient from the list and click Login. Review the sandbox permission screen and click Approve.
4. The browser returns to [index.html](index.html). A successful launch shows a personalized welcome, demographics, recent results or an availability message, and the therapy check-in. Data varies by patient.
5. For a short example, enter “Walk to the park” as the first goal. Select a pain level and body area. Choose Save & review sharing.
6. Under Kill the Clipboard, select one available record item and the first goal. Review the preview, use fictional initials and choose Create my QR code. Use Copy link and open it in a separate private window, or scan the QR code. Confirm the selected information appears and unchecked items are absent.
7. Close the shared summary and sign out in the original tab. If the sandbox fails to load, retry the start URL in a fresh session. The health check verifies static hosting only.

   
Working app and clear purpose
Patients preparing for a PT or OT appointment can describe which activities are difficult and what they hope to regain. Beyond basic sign-in and record display, the app adds three ranked goals, a visual pain scale, a selectable body map, daily activity ratings, home safety questions and a patient-controlled summary for the therapist.


FHIR data retrieval and use
The app reads Patient and Observation from the SMART Health IT R4 sandbox. It makes no FHIR writes.
- In [start (line 718)](index.html#L718), client.patient.read() requests GET Patient/{id} using the authorized patient context. Patient.name, gender and birthDate supply identity and calculated age.
- [loadResults (line 344)](index.html#L344) builds GET Observation?patient={id}&code={tokens} with client.patient.id. Tokens use the LOINC system and a comma-separated list of codes. The SDK follows result pages. The app checks Observation.subject.reference against the patient and skips cancelled or entered-in-error results.
- Height uses 8302-2 and weight uses 29463-7. Blood pressure prefers panel 85354-9 and reads component codes 8480-6 and 8462-4 for systolic and diastolic pressure. Without a panel, the app uses separate readings only when their date strings match. Undated readings cannot establish that they were measured together.
- [loadTherapy (line 403)](index.html#L403) searches the same patient's Observations with _elements=subject,status,code,effective,issued,value. It matches supported occupation codes and explicit labels for occupation, diagnosis and fall risk. It reads text, coded or yes/no answers. This limited search can miss information stored elsewhere. Medication answers come from the patient.

  
SMART workflow and settings
[Launch configuration (lines 21-43)](launch.html#L21-L43) uses the browser library fhirclient 3.0.1. This is a standalone patient launch. The user starts in the app. There is no EHR launch token. The sandbox supplies patient context through authorization.
- iss is the FHIR base URL. The default is built from the encoded simulation options below. A supplied iss parameter can override it. Use the default for this demonstration.
https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir
- Discovery uses the FHIR base plus /.well-known/smart-configuration to find authorization and token endpoints.
- Client ID my_web_app publicly identifies this browser client in the sandbox. It cannot authorize data access by itself. A browser app cannot safely hold a client secret.
- Redirect URI index.html resolves to https://lamiaomar95.github.io/FHIR/index.html. The authorization server checks allowed callbacks so a code goes to the intended app. Registered deployments must match the configured URI exactly.
Requested scope	Meaning and use
launch/patient	Request a patient context during standalone launch.
openid	Request OpenID Connect authentication and an ID token.
fhirUser	Request the signed-in user's FHIR identity claim. The app uses patient context for chart selection.
patient/Patient.read	Read the selected patient's demographics.
patient/Observation.read	Search and read the selected patient's measurements and other observations.
patient/AllergyIntolerance.read	Allergy records. Retained starter permission, unused.
patient/Condition.read	Conditions. Retained starter permission, unused.
patient/MedicationRequest.read	Medication orders. Retained starter permission, unused.
patient/Immunization.read	Immunizations. Retained starter permission, unused.
The server may grant fewer permissions than requested. The granted access determines which requests succeed. Removing unused scopes is a planned least-privilege improvement.
1. FHIR.oauth2.authorize() starts discovery and redirects the browser to the authorization endpoint with client ID, redirect URI, requested scopes and state.
2. After sandbox login and approval, the authorization server redirects to the callback with a short-lived authorization code and state.
3. [FHIR.oauth2.ready() (line 721)](index.html#L721) handles the callback through the SDK, which uses saved launch state and exchanges the code at the token endpoint when needed. It returns a client with authorized patient context.
4. The SDK uses the access token as a bearer credential for Patient and Observation requests.


The authorization code, ID token and access token have different purposes.
Accuracy and limitations
The app compares effectiveDateTime or, if absent, issued, and displays the newest matching valueQuantity with its unit and available date. Height and weight are rounded to two decimal places for display. An issue date may differ from the measurement date. “Not recorded” means no usable matching value was found. It cannot rule out a diagnosis or fall risk. An empty measurement search has its own message. A failed search leaves the patient identity visible. Patient answers and review prompts are self-reported and require clinical confirmation.


Responsible development
Use only synthetic sandbox records and fictional check-in answers. Keep passwords, callback parameters, access tokens, private links and secrets out of GitHub, screenshots and submission materials. The SDK handles session credentials in the browser. The app contains no embedded client secret. Saved answers are stored in the current tab by server and patient. Signing out clears session storage. The app does not update an EHR, provide a diagnosis or support production clinical use.


Kill the Clipboard
Patients can reuse chart details without typing them again. They choose fields from the record and saved check-in, preview the selection and generate a QR code or copy a link. The summary includes the entered name or initials and creation time. The recipient opens a read-only snapshot with record items labeled separately. The recipient does not get the patient's SMART token or a live connection to the chart.

This is a custom QR workflow. It does not implement IPS or the SMART Health Links standard. The browser encrypts the snapshot with AES-GCM and includes the key in the same URL fragment. Anyone with the full link or QR code can read it without signing in. A copy has no expiry or revocation and can become outdated. Signing out cannot recall it. Large selections may exceed QR or messaging limits. Choose fewer items or use the copy link option. Future work includes authenticated recipients, expiration and revocable sharing.
