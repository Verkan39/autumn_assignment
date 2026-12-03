1. Amenity is a string, we will make it a foreign key to a proper amenity model
2. Older redis structure :
 i. recent/active lookup : hash , to see for a particular person, which visit is open
 ii. open visits : sorted set, to see all open visits with time order
 iii. completed visits : sorted set, to see all the completed visits with time order
 iv. all visits : sorted set, to see all visits with time order
3. Currently these logs, store fields, person_id, amenity, name, branch, gender, user_type, entry_time, exit_time, purpose, visitors_residence(only in case of visitors) and host_id (only in case of visitors).
4. Authentication : ChannelI OAuth ; Authorisation : DigiPravesh Roles and permissions
    Flow of authentication and authorisation :
    During login, when ChannelI returns a code, then using the OAuth access token, the backend retrieves the user's information from Channel i.And then checks on the server if that person is a admin or a gatekeeper, if so, it retrieves the token of that gatekeeper/admin, and then sends that token to the phone app. Now whenever a request is sent, that token is sent as "authorisation" header and is used to verify that the request has come from a gatekeeper/admin.
5. When a QR is scanned, and we need to retrive a student's data, we use get_user function from ChannelI. on the existing backend, we have the following infos being retrieved, full name, branch, current year, residence, gender, department, profile photo URL, graduation type as :
Full name	person.full_name
Branch	person.student.branch.name
Current year	person.student.current_year
Residence	person.residentialinformation.residence.name
Gender	person.biologicalinformation.gender
Department	person.facultymember.department.name
Profile picture URL	person.display_picture.url
Graduation type	person.student.branch.degree.graduation[0]
6. The user is divided into three parts, UG PG and Staff  *Faculty comes under staff
7. Flutter app uses as a WebView, which is a browser through which OAuth requests are sent.
8. In current version, the tokens are being stored in flutter_secure_storage, which is different from generating a non-exportable cryptographic private key in the Android Keystore or iOS Secure Enclave, which our requirements say
9. Our Older QR, contains only an identifier, say "student:25323049", and now we will have the newere QR carry a signed presentation with selective disclosures and proof of possession of holder's private key.