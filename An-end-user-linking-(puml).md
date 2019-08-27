@startuml

'hide footbox
'skinparam handwritten true
autonumber "**[##]**"

title An end-user linking

actor User
participant "Your Service  " as TenantService
participant "Your Mobile Application    \n(with Okay SDK)" as OkaySdk
participant "Okay Service " as OkayService


User -> TenantService : Clicks\n//Connect to service//

TenantService --> TenantService : Generates a\n**userExternalId**
note right
Every user of your service
must have a unique userExternalId
endnote
|||

TenantService -> OkayService : Request a linking code for the user\n//ServerLinkUserRequest//
OkayService --> OkayService : Generates a\n**linkingCode**
OkayService -> TenantService : **linkingCode**\n//ServerLinkUserResponse//
|||

TenantService -> User : Shows\n**linkingCode**
note right
On your web site you can
show a "raw" linkingCode or display
a QR-code image from   //linkingQrImg//  field
endnote

...

User -[#blue]> OkaySdk : Clicks\n//Add a new service//\nand enters the **linkingCode**
note right
An end-user can enter a linkingCode
manually or using a OR-code scanner
endnote

OkaySdk <-[#blue]-> OkayService : Internal protocol\ncommunication
note right
That communication is hidden from
developers of your mobile application.
They just need to trigger linking
process in the Okay SDK
endnote

OkaySdk -[#blue]> User : A new service is added

...

OkayService -> TenantService : User with  **userExternalId**  is linked\n//ServerLinkUserCallback//
note left
The callback notifies your
service that user with userExternalId
is linked. When the linking fails
the callback is not sent
endnote

@enduml
