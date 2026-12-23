# Permission Keys

> List of default permissions.

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

Permissions are represented as <b>keys</b>, each serving as a unique identifier for a specific permission. One or more keys can be grouped together and assigned to a <b>keychain</b>.<br>

<div class="alert alert-info" role="alert"><div class="h4 alert-heading" role="heading">Customizable Permissions</div>

Default permissions can be easily customized by simply creating your own keychains and roles.</div>


<div class="alert alert-info" role="alert"><div class="h4 alert-heading" role="heading">Contributing to Permission Keys</div>

To contribute permission keys, see the <a href='/docs-preview/pr-preview/pr-1/reference/extensibility/authorization/#adding-a-new-permission-key'>Adding a New Permission Key Guide</a>. This guide explains Meshery's extensible authorization system.</div>


<div style="overflow-x:auto;">


| Category | Key Name | Description | Key ID |
| --- | --- | --- | --- |
| Catalog | Share Design | Share design with anyone within your organization, and make your design easily accessible to all relevant team members. | d9ae2b08-762f-418f-916f-43de736b53e2 |
| Catalog | Clone Design | Clone any published design to customise it according to your use cases | 94a12f80-3c45-4a1f-afb2-a68b909d0d7f |
| Designs | View Designs | View all public and published designs of other team members and private of signed-in user | 3798736d-1f5d-41b3-876f-f3f01453dd15 |
| Filters | View Filters | View all public and published filters of other team members and private of signed-in user | df41c45f-7c73-49c2-a055-0584fdcec1c1 |
| Filters | Publish WASM Filter | Publish WASM Filter | 173d99b7-3820-4c0c-88b2-a8455bd7a6b5 |
| Filters | Unpublish WASM Filter | Unpublish WASM Filter | 773f0a4d-ba04-40ed-9298-59ac8749804a |
| Catalog Requests | View Catalog Requests | View the catalog publication request queue | 30b68d69-d199-48fd-b4ff-54b5282c5c03 |
| Catalog Requests | Approve Catalog Request | Approve catalog publication requests | 66fbc8c0-b08a-494b-8c60-68ee1b607176 |
| Catalog Requests | Deny Catalog Request | Deny catalog publication requests | b9137717-a20a-44e8-a2f9-94dc3d1a6dcb |
| Designs | Create new design | Create new Meshery design | 14bd933e-83b7-464d-9a4d-d8c8eb9682ab |
| Designs | Import Design | Import a design | cc040d21-3160-4a96-8efa-833487a234cd |
| Designs | Publish Design | Publish a design | 9e66bdec-4177-42f9-8cec-d9eb52a12c38 |
| Designs | Unpublish Design | Unpublish a design | c1595c90-b85b-4ac7-b921-f08959926db3 |
| Designs | Validate Design | Validate a design | da5339dd-a4bc-4b91-8865-d8a703656516 |
| Designs | Deploy Design | Deploy a design | 595b921a-ea1e-4611-83f0-503db0eeb94d |
| Designs | Undeploy Design | Retract all resources used in a Meshery design from the cluster | 16b11ffa-7b92-4666-a0ff-191df9cd18b2 |
| Designs | Details of design | Set design information or details of a design | 10a03036-53a0-40b3-9f69-6daab852e434 |
| Designs | Edit design | Edit a design | 7f2b7084-4533-4824-b688-50cf35de7ef8 |
| Designs | Delete a design | Delete a design | f024fcf7-3c3d-4521-b83e-6d659353ca0e |
| Designs | Evaluate Relationships | Evaluate relationships inside a design | c7752be7-5c0f-465d-a8ba-5594acd08b93 |
| Designs | Download a design | Download a Meshery design in OCI or YAML format | 64de96b7-60db-4aab-b311-afc64066b2c4 |
| Filters | Import Filter | Import a filter | cb79d7fb-19de-45fa-aaf5-0a0afc832bf8 |
| Filters | Download a WASM filter | Download a WASM filter | 24325b2c-5e08-4ba8-809f-8a4a1bf91084 |
| Filters | Details of WASM Filter | Check information or details of a WASM filter | 86c457b5-b9ec-4223-af1f-30a5be67d69d |
| Filters | Edit WASM filter | Edit WASM filter | 88cd144e-806e-472a-a31a-ef6d64643291 |
| Filters | Clone WASM Filter | Clone WASM filter from catalog, which allows customizing filter and use it in design | c84718ca-7479-4ad9-a2b7-a5784baa51fb |
| Filters | Delete WASM Filter | Delete WASM filter permanently from catalog. | 9225d5a7-7255-49be-9233-daeabefae306 |
| Content Items | View Content Items | View the content items of the organization | 5cd87dc9-02c6-44a0-a019-281f7295ad08 |
| Content Items | Create Content Item | Create a content item in the organization | 5fb97ae1-49ed-490c-b17a-377bf5558585 |
| Content Items | Edit Content Item | Edit a content item of the organization | 06858261-c7eb-464a-a4b7-e29792a7ae54 |
| Content Items | Delete Content Item | Delete a content item of the organization | 129d0297-1091-40e4-8d4a-5262b3378305 |
| Extensions | Install extension | Install or enable or disabble extensions in Meshery | 24f41e98-7ce1-40c4-a82d-4ae0294d237d |
| Extensions | View Meshery User Preferences | View all user preferences in Meshery UI | cdec6212-bbbf-4cab-b10d-76d12bee7e56 |
| Extensions | View Extensions | View all extensions on the extension page | c1330df4-1bbe-4d5d-8828-f4bd9ee989e5 |
| Users | View All Kubernetes Clusters | View all configured Kubernetes clusters | b99a9a0a-2cb9-4be7-8251-14a249e4038e |
| Users | Leave Team | Leave a team | 680b9fcb-6d8d-448d-8012-4b792d71c52e |
| Teams | View Team | See only teams to which you are a member. See all other members within those teams. | 27447fb0-be46-4497-8366-c34e24920f22 |
| Teams | View Teams | See all teams of which you are an administrator. See all members of those teams. | 6ecbbe79-c392-43bd-b7b6-ecdec019e24c |
| Teams | View All Teams | See all teams within an organization. See all members of all teams. | 8b94dd6b-234f-4c89-86cf-b029e0090255 |
| Teams | Add User to Team | Directly create a new user account within a team. | 88b9a857-d012-4c6d-a129-4ce65b63b018 |
| Teams | Invite User to Team | Send a request for a user to join a team. | f224ecf3-b105-4d81-9886-77127073a6ca |
| Teams | Remove User from Team | Discontinue user membership of a team and team resources. | e996c998-a50f-4cb8-ae7b-77127073a6ca |
| Teams | Create Team | Establish new team for organizing groups of users and resource access. | 41a9eb36-b99b-4715-8140-780f97d3c6a0 |
| Teams | Delete Team | Dissolve a team and all user memberships. Leave associated resources intact. | bbb691b6-8664-44c7-8ea7-9c46b1ca1e8b |
| Teams | Edit Team | Edit a team and add new members to it. | 6cf69881-0be0-4723-b5f0-031b7847509a |
| Teams | Remove Roles from Team members | Remove roles from users in a team. | ed3dbd2d-52f8-4608-87e0-7f2999a4518c |
| Teams | Assign Roles to Team members | Assign roles to users in a team | 06f33eca-950c-4daa-b46d-e73af39e0868 |
| Teams | Open Team Invite | This governs the team's invitation permissions, determining whether the team is allowed to extend invitations to new individuals to join through open invite link. | 6086c0a5-cd79-48ca-8c9f-a0e0ad75343c |
| Organizations | Create Organization | Establish new organization for organizing teams, users, and resource access. | 17a6fa82-cdab-46db-a7ce-a9d0a1bbf40f |
| Organizations | Edit Organization | Edit organiaztions and add teams to it | d39a34fb-0ccf-4c80-8a6c-b545c8db869a |
| Organizations | Add User to Organization | Directly create a new user account within an organization. | 33bf7a57-f787-4208-b01c-ad9b9d9c6b6c |
| Organizations | Invite User to Organization | Send a request for a user to join an organization. | c8489026-11ab-4753-a445-8e20fc032c38 |
| Organizations | Remove User from Organization | Discontinue user access to organization, teams and resources; cease billing accrual. | 3ed858e4-418d-4220-9d4c-a217fd466d86 |
| Organizations | Promote or Demote User to Org Admin | Elevate or remove organization level administrative privileges. | 0ddd82df-27ed-4781-a91a-ec1dbeb620d0 |
| Organizations | View Org | See only organizations to which you are a member. See all other members within your membership teams. | 49f02947-0c8d-4b2d-af53-f50ce18f8861 |
| Organizations | View Organizations | See all organizations of which you are an administrator. See all members of those organizations. | 172fa7d3-0d8a-4646-a789-bf64f52ba40b |
| Organizations | View All Organizations | See all organizations within a Cloud deployment. See all organizations, teams, and users. | e996c998-a50f-4cb8-ae7b-f2f1b523c971 |
| Organizations | Remove Roles from Organization members | Remove roles from users in an organization | 8a003a11-a909-425a-bd23-d8ba14972c89 |
| Organizations | Assign Roles to Organization members | Assign roles to users in an organization | 0d455711-6205-422b-9de7-05933fe2aeb2 |
| Connections | Add cluster | Add Kubernetes cluster | fce15b20-78ac-42af-b79c-b8f19bdb0802 |
| Connections | Change connection state | Change connection state | 14ac9622-3170-4580-8403-ed7a584f90ef |
| Connections | Flush Meshsync data | Clearing the database by clicking on the `Flush MeshSync` | 8dd4c54a-bccd-4fb3-a18c-269195653a91 |
| Connections | Register discovered Meshsync resource | Register discovered Meshsync resource to change state to connection | 214ad6b1-df4d-44a6-8872-8ad1f751ef68 |
| Connections | Delete a connection | Delete a connection | 61afb8c2-cda6-4175-aad9-74ff87fed323 |
| Settings | View Settings | View settings in Meshery | fdc038e3-1fdf-403a-af8a-53c0de8d7820 |
| Settings | Connect adapter | Configure and connect to Meshery adapters | c93bd211-1dac-42cc-9086-859288826d1b |
| Settings | Connect Metrics | Configure and connect to metrics like Grafana and Promethues | b0aee906-c549-445f-be0c-b98b04d47d09 |
| Settings | View Metrics | View already configured metrics | 7fe36f60-fd0a-4fda-84e5-c64a04c3ad06 |
| Settings | View Registry | Explore entities within capabilities registry | cc069117-08cc-44e3-9c61-ae0eeca0bcf1 |
| Performance | Add performace profile | Add a new performace profile | b2861578-c573-45fe-a95e-0356d56e1d1b |
| Performance | Run test | Run a test on performance profile | 06de2b07-b4f4-4701-b87f-d92ebb66ba42 |
| Performance | View Results | View results of performance tests | 0c757cc7-4038-4d9b-9b60-fa8d9fc9d27e |
| Performance | Edit performance test | Edit performance test | 33aa5c47-a8aa-4ad5-9950-7c17042c001d |
| Performance | Delete performance test | Delete performance test | 84aa9d3c-3d4b-4587-947d-ae17b2dcd5f5 |
| Performance | View performance profiles | View all performance profiles | 6593ac26-820b-4e87-be32-64ee740ea204 |
| Cloud native infrastructure lifecycle | Manage cloud native infrastructure life cycle | This permission grants the user the ability to manage infrastructure life cycles within meshery. Meshery allows users to visualize, work on and manage various cloud native technologies. | 255fd148-e3fd-4408-a48c-0d157a57d4d9 |
| Cloud native infrastructure lifecycle | Manage cloud native infrastructure configuration | Manage configuration for applications like EmojiVoto, HTTPBin, Image Hub, Istio Book Info | 0eb0558d-9b21-4e50-b4c6-bd8e9e3414f5 |
| Cloud native infrastructure lifecycle | Apply cloud native infrastructure configuration | Configure infrastructure with some predefined options like Automatic Sidecar injection, Envoy Filter, Policy | 3f20a106-24f5-4da6-a8eb-6eddaad50944 |
| Cloud native infrastructure lifecycle | Validate cloud native infrastructure configuration | Validate cloud native infrastructure  configuration against best practices like Analyze Running Configuration, SMI conformance | 8bb93f97-fcfb-4827-9fed-f931fdca7b95 |
| Cloud native infrastructure lifecycle | Apply custom cloud native configuration | This permission grants the user the ability to apply custom configuration and customize existing configuration of thier cloud native infrastructure | 2f4e2300-4c7e-4d48-95aa-74614a4826fe |
| Cloud native infrastructure lifecycle | Deploy cloud native infrastructure | This permission grants the user the ability to deploy their infrastructure to a cluster through Meshery. Meshery allows users to visualize, work on and manage various cloud native technologies | f7e70ffb-333d-43b3-a76e-0e6c63b9fbfa |
| Cloud native infrastructure lifecycle | Undeploy cloud native infrastructure | This permission grants the user the ability to undeploy their infrastructure from a cluster through Meshery. Meshery allows users to visualize, work on and manage various cloud native technologies | 6e7f6f4f-4321-4e42-9eff-6a8323f32e84 |
| Cloud native infrastructure lifecycle | View cloud native infrastructure | This permission grants the user the ability to view all cloud native infrastructure in Meshery. Meshery allows users to visualize, work on and manage various cloud native technologies. | fdc485dc-f68b-405c-9e54-7b9a7254c282 |
| Connections | View Connections | View all connections within an environment | b35c9ce0-e787-4de6-8560-631007b0b947 |
| Environments | View Environment | See all environments within an workspace. | e3656bbc-fba2-483d-9996-34f8614cd21b |
| Environments | Create Environment | Create a new environment | a97b7f3b-3349-4a86-b917-2ce0b64a540b |
| Environments | Delete Environment | Dissolve environment and all connection memberships. Leave associated resources intact. | 70747966-dfad-4523-93ce-bd7421258955 |
| Environments | Edit Environment | Edit environment and it connection membership | 145ab6ed-b4b6-4e34-ada5-78dada250f89 |
| Environments | Assign connections to environment | Add new connections to environments | 52cbe0b8-9aa7-4605-8eed-aa37e595adbb |
| Environments | Remove connections from environment | Remove connections from environment, | 65648682-e47f-43d7-a5ad-dc042803f951 |
| Catalog | View Catalog | View all items in catalog | 0cd05106-36b6-4393-a08e-4222fc10c8de |
| Workspace | View Workspace | See all workspaces within an organization | bc9379e8-dc18-4655-b53c-c641271c4ba3 |
| Workspace | Delete Workspace | Dissolve workspace and all team and environment memberships. Leave associated resources intact | 09eb0507-2f14-4bc4-92c5-9e26a4efbd5e |
| Workspace | Edit Workspace | Edit workspace and it's team and environment membership | 4112230f-5d1e-4d30-9790-942ad5c1dc50 |
| Workspace | Create Workspace | Create new workspace | eb42ac41-a883-465e-843c-d64e962a3a0e |
| Workspace | Assign team to workspace | Add new team to workspace | 6ab4263b-0bb3-492e-9878-6936a5b6312f |
| Workspace | Remove team from workspace | Remove team from workspace | c4ed82f5-783d-4451-9b34-44f50cae71df |
| Workspace | Assign environment to workspace | Add new environment to workspace | f421fc20-c14a-4282-b526-776c6cacfd99 |
| Workspace | Remove environment from workspace | Remove environment from workspace | d0657715-80fb-4b00-af27-b78bb0fa56df |
| Workspace | Assign Designs to Workspaces | Assign designs to workspaces | 64a1bad5-30f1-431a-aea0-8073d14a0262 |
| Workspace | Remove Designs from Workspaces | Remove designs from workspaces | 076515f1-f696-4211-ae27-58d5463a229e |
| Settings | Reset Database | Reset Meshery database | 84fc402c-f33e-4a21-a0e3-e14f9e20b125 |
| Administration | View Academy Metrics | View and assess the performance of learners and of your organization's academy content. | 045fad17-d2cc-46e8-bb10-f9ee026c799f |
| Operator | View Views | See all views within a workspace | 4b3117e6-176c-4d9b-8e09-4278d2f48280 |
| Operator | Delete View | Dissolve environment and all connection memberships. Leave associated resources intact. | 48076416-bc07-456b-bbea-49bdca239d0f |
| Operator | Assign Views to Workspace | Add new views to workspace | fb6c987b-e54c-4016-b3f3-0488228ee998 |
| Operator | Unassign Views from Workspace | Remove views from workspace | f77d74ef-1cae-4527-b45e-ecc1431681df |
| Credentials | View Credentials | - | 96759f76-4add-45f8-b4ef-d4ace5ab1bc4 |
| Tokens | Download Token | - | ee5fc23e-d629-4c7b-8169-27e526394e8b |
| Roles | Assign User Roles | - | 9a84a76a-0a16-11ee-be56-0242ac120002 |
| Claims | View Claims | See the claims in your organization, active and past, and which connection and member holds each. | 93696d4c-48db-415e-aac9-778390896093 |
| Claims | Take and renew claims | Take a claim on a resource of your organization with one of your own connections, and renew it. | 1450f30c-6664-4107-9818-eca7508182d5 |
| Claims | Release claim | Release a claim you hold and record its outcome. | 6789de53-1b28-407f-90dc-bf290eb28cf6 |
| Claims | Release claims of other members | Release a claim another member of your organization holds, for example a hold left by a computer that went offline. | 2ae5e1c0-8f91-4777-a3b4-bc5cf662ecb7 |
| Schedules | View Schedules | View the schedules of the organization, when each runs next and which connection holds each one | 9eba0b6a-08d1-42a2-a2fa-dd5fc5aeb542 |
| Schedules | Create schedule | Create a schedule in the organization | 135c39f9-0a98-4db6-a7cd-42e903ab9d32 |
| Schedules | Edit schedule | Change a schedule of the organization, including pausing and resuming it | 6767b9a0-d138-4672-a8ba-26ce6e217c48 |
| Schedules | Delete schedule | Delete a schedule of the organization | d2ab90ab-7abb-4aa3-a38a-24ed4b6b1665 |
| Schedules | Assign schedules to workspaces | Link a schedule of the organization to a workspace, or remove the link | 264bda82-2676-41a2-bfff-2d90c7bf52f0 |
| Watches | Watch Keywords | Create and run keyword watches in Blowhorn: scheduled keyword searches of Reddit, Bluesky and GitHub whose findings are kept for review. | fe969818-3638-4f11-a821-2586bb396d95 |

</div>
