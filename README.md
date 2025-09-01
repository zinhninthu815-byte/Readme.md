flowchart TD

%% Main Page
A[Main Page] --> B[Sign In]
A --> C[Log Out]
A --> D[Search Button]
A --> H[History Panel]
A --> I[Search/Voice-to-Text Box]

%% User states
B --> E[User = Signed In]
C --> F[User = Guest]

%% Guest Constraint
F --> G{Questions Asked < 10?}
G -->|Yes| J[Ask Question (Text/Voice)]
G -->|No| K[Prompt: Please Sign In]

E --> J[Ask Question (Text/Voice)]

%% Voice Assistant Flow
J --> V1[Voice Assistant]
V1 -->|Voice → Text| J
M --> V2[Convert Answer to Voice]
N --> V2[Convert Answer to Voice]

%% Asking Flow
J --> L[Check Database]
L -->|Answer Found| M[Retrieve Answer from DB]
L -->|Not Found| N[Call API → Get Answer]

%% Store & Display
M --> O[Save to History Panel + Show Answer]
N --> O[Save to History Panel + Show Answer]

%% Voice Output
V2 --> O

%% Search Functionality
D --> P[Search Previous Questions]
P --> H# Readme.md
