# Music Streaming System – Architecture

This document contains our architecture work for the core features
Song Upload, Catalogue Search and Audio Streaming (see `features.md`).

## Contents

- [Task 2: Architecture decomposition](#task-2-architecture-decomposition)
  - [Why we split the modules like this](#why-we-split-the-modules-like-this)
  - [Shared modules](#shared-modules)
- [Task 3: Dependencies](#task-3-dependencies)
  - [Main design choices](#main-design-choices)
- [C4 model](#c4-model)
  - [Level 1: System Context](#level-1-system-context)
  - [Level 2: Containers](#level-2-containers)
  - [Level 3: Components](#level-3-components)
    - [Artist Portal](#artist-portal)
    - [Listener App](#listener-app)
    - [Song Management Service](#song-management-service)
    - [Media Processing Worker](#media-processing-worker)
    - [Search Service](#search-service)
    - [Catalogue Sync Worker](#catalogue-sync-worker)
    - [Streaming Service](#streaming-service)
  - [Assignment of responsibilities](#assignment-of-responsibilities)
  - [Deployment](#deployment)
    - [Production](#production)
    - [Development](#development)
  - [Dynamic views](#dynamic-views)
    - [Song Upload](#song-upload)
    - [Catalogue Search](#catalogue-search)
    - [Audio Streaming](#audio-streaming)

## Task 2: Architecture decomposition

For each business area (one per core feature), we placed every responsibility in a layer
(Presentation, Business/Application, Persistence/Infrastructure). Then we grouped the
responsibilities that belong together into modules.

![Task 2 - Architecture decomposition](data/task2.png)

Lucid diagram: [Task 2 - Architecture decomposition (Lucidchart)](https://lucid.app/lucidchart/8a13cb37-50fd-452a-9b3b-f8d91db97765/view)

### Why we split the modules like this

**Song Upload**

- Upload Manager: all its steps work one after another to accept one valid upload.
- Media Processor is separate because converting audio is slow and must scale on its own.
- Publication Notifier is only responsible for notifications: it tells the artist the result of the upload.

**Catalogue Search**

- Search Engine: each step uses the result of the step before to answer one search.
- Index Updater is separate because it runs in the background: it watches the catalogue for new or deleted songs and updates the index.

**Audio Streaming**

- Player App runs on the listener's device; all its responsibilities are needed for continuous playback.
- Access Checker: all its responsibilities answer one question: "can this listener play this song now?"
- Audio Delivery Network is separate because it carries the biggest load and must scale on its own.

### Shared modules

- Catalogue Repository: used by Upload, Search and Streaming
- Media Storage: used by Upload and Streaming
- Audit Logger: can be used by all features

## Task 3: Dependencies

We kept only the modules, added the databases and the external elements (Artist, Listener,
User Accounts), and drew the dependencies between modules.

![Task 3 - Architecture dependencies](data/task3.png)

Diagram: [Task 3 - Dependencies (Lucidchart, page 2)](https://lucid.app/lucidchart/8a13cb37-50fd-452a-9b3b-f8d91db97765/view)

### Main design choices

- Song Upload does not depend on Search: Index Updater watches the Catalogue Repository for new or deleted songs.
- Catalogue Repository and Media Storage are the shared modules: Upload writes to them, Search and Streaming read from them.
- User Accounts is an auxiliary feature, so it is shown as an external system.

## C4 model

### Level 1: System Context

![C4 Level 1 - System Context](data/c4_context.png)

### Level 2: Containers

![C4 Level 2 - Containers](data/c4_containers.png)

Main points of the container diagram:

- The artist uses a **Song Management Service**: it uploads, edits and deletes songs.
- The **Processing Queue** sends the uploads to the **Media Processing Worker**.
- The **Song Management Service** saves the original files in the File Storage; the queue only carries a reference to
  the upload, and the Media Processing Worker reads the original files from the File Storage.
- The **Catalogue Sync Worker** checks the Catalogue Database for new and deleted songs and play counts,
  and updates the Search Index (see Level 3 below).

Why the Catalogue Sync Worker is a separate container (and not a component of the Search Service):

- It runs in the background on a schedule, while the Search Service answers listener requests.
- The Search Service runs on many instances to handle the search load. The sync worker must run on **one instance**:
  if it ran inside every Search Service instance, each song would be added to the index several times.
- It is the only container that writes to the Search Index; the Search Service only reads from it.
- If the worker stops, search still works; the index is only a bit late.
- The Song Management Service and the Streaming Service do not need to know about search: they only write to the Catalogue Database.

### Level 3: Components

There is one component diagram for each application container of the L2 diagram.
The other L2 containers store or carry data (Processing Queue, Search Index, Audio Delivery Network,
Catalogue Database, File Storage, Audit Log Database, Search Log Database, Play History Database):
they are technical services that we configure, not code that we write, so they have no components.

#### Artist Portal

![C4 Level 3 - Artist Portal](data/c4_components_artist_portal.png)

- **Upload Form**: lets the artist choose the files and fill in the song information; shows the progress and the result.
- **Song Editor**: edits and deletes the artist's songs.
- **Upload Client**: sends the files in small parts and continues after connection problems.

#### Listener App

![C4 Level 3 - Listener App](data/c4_components_listener_app.png)

- **Search Screen**: search box, suggestions while typing and results.
- **Player Screen**: playback controls (play, pause, jump, skip).
- **Playback Client**: asks the Streaming Service for audio links and reports plays.
- **Audio Engine**: loads parts in advance, decodes the audio, adapts the quality and the volume, continues after short connection problems.

#### Song Management Service

![C4 Level 3 - Song Management Service](data/c4_components_song_management.png)

- **Song API**: entry point for the Artist Portal; receives files and song changes and continues interrupted uploads.
- **Artist Checker**: checks with User Accounts that the user is an artist.
- **File Validator**: checks the audio and cover format, size and that the files are not damaged.
- **Song Information Manager**: checks the song information and the ISRC code, creates, edits and deletes songs in the catalogue.
- **Upload Scheduler**: puts the upload in the Processing Queue.
- **Publication Notifier**: receives the end of processing and updates the song status (published or failed).
- **Audit Logger**: records uploads and song changes in the Audit Log Database.

#### Media Processing Worker

![C4 Level 3 - Media Processing Worker](data/c4_components_media_worker.png)

- **Upload Consumer**: takes the next upload from the Processing Queue, runs the processing steps and reports the end of processing.
- **Audio Converter**: converts the audio into streaming formats and qualities.
- **Loudness Analyzer**: measures the volume level and calculates the volume adjustment.
- **Image Resizer**: creates several sizes of the cover image.
- **Media Files Handler**: reads the original files from the File Storage and saves the processed files.

#### Search Service

![C4 Level 3 - Search Service](data/c4_components_search.png)

- **Search API**: receives search texts and chosen results; returns suggestions and results.
- **Query Processor**: cleans the search text and handles spelling mistakes.
- **Search Engine**: finds matching songs, artists and albums, and suggestions, in the Search Index.
- **Result Ranker**: orders by match and popularity, hides unavailable songs, groups by type and splits into pages.
- **Search Logger**: records search texts and chosen results in the Search Log Database.

#### Catalogue Sync Worker

![C4 Level 3 - Catalogue Sync Worker](data/c4_components_catalogue_sync.png)

- **Catalogue Change Detector**: regularly checks the Catalogue Database for new and deleted songs and new play counts.
- **Index Updater**: adds, removes and updates songs in the Search Index.

#### Streaming Service

![C4 Level 3 - Streaming Service](data/c4_components_streaming.png)

- **Playback API**: receives play requests and play reports from the Listener App.
- **Access Checker**: checks the login, that the song is available in the listener's country, and one device at a time per account.
- **Stream Provider**: finds the audio files and creates temporary, secure links to the Audio Delivery Network.
- **Play History Recorder**: saves each play (listener, song, time, duration) in the Play History Database.
- **Play Counter**: counts a play only after 30 seconds and updates the play counts in the Catalogue Database.

### Assignment of responsibilities

Each group of responsibilities from `features.md` and the containers and components that take it.

**Song Upload**

| Responsibilities (features.md) | Container | Components |
| --- | --- | --- |
| Upload (steps 1, 3): form and progress | Artist Portal | Upload Form |
| Upload (steps 1, 3): continue after a connection problem | Artist Portal, Song Management Service | Upload Client, Song API |
| Upload (steps 1, 3): receive the files | Song Management Service | Song API |
| Upload (steps 1, 3): check that the user is an artist | Song Management Service | Artist Checker (with User Accounts) |
| Upload (steps 1, 3): check the audio file and the cover image | Song Management Service | File Validator |
| Song information (step 2): check the information and the ISRC, link to artist and album | Song Management Service | Song Information Manager |
| Audio processing (steps 4, 5): queue and background processing | Song Management Service, Processing Queue, Media Processing Worker | Upload Scheduler, Upload Consumer |
| Audio processing (steps 4, 5): convert the audio | Media Processing Worker | Audio Converter |
| Audio processing (steps 4, 5): volume level and adjustment | Media Processing Worker | Loudness Analyzer |
| Audio processing (steps 4, 5): sizes of the cover image | Media Processing Worker | Image Resizer |
| Storage (step 6): save the audio files and images | Media Processing Worker, File Storage | Media Files Handler |
| Storage (step 6): save the song in the catalogue | Song Management Service, Catalogue Database | Song Information Manager |
| Publishing (step 7): tell the artist the result | Song Management Service, Artist Portal | Publication Notifier, Upload Form |
| Publishing (step 7): audit log | Song Management Service, Audit Log Database | Audit Logger |

**Catalogue Search**

| Responsibilities (features.md) | Container | Components |
| --- | --- | --- |
| Search input (steps 1, 2): receive the text, suggestions while typing | Listener App, Search Service | Search Screen, Search API, Search Engine |
| Search processing (step 3): clean the text, spelling mistakes | Search Service | Query Processor |
| Search processing (step 3): find matches in the search index | Search Service, Search Index | Search Engine |
| Ordering & filtering (step 4): order, hide unavailable songs, group by type | Search Service | Result Ranker |
| Result display (steps 5, 6): extra information and cover images | Search Service, Search Index | Search Engine (the index keeps this information) |
| Result display (steps 5, 6): split into pages | Search Service | Result Ranker |
| Result display (steps 5, 6): show the results | Listener App | Search Screen |
| Search history (step 7): record searches and choices | Search Service, Search Log Database | Search Logger |
| Search index (step 8): detect new, deleted and unpublished songs, update popularity | Catalogue Sync Worker | Catalogue Change Detector, Index Updater |
| Search index (step 8): save the index and keep it available | Search Index | – |

**Audio Streaming**

| Responsibilities (features.md) | Container | Components |
| --- | --- | --- |
| Access check (steps 2, 3): login, availability, one device at a time | Streaming Service | Access Checker (with User Accounts and the Catalogue Database) |
| Audio delivery (steps 4, 5): find the audio files, temporary secure links | Streaming Service | Stream Provider |
| Audio delivery (steps 4, 5): send the audio in small parts, cache close to listeners | Audio Delivery Network | – |
| Audio delivery (steps 4, 5): change the quality with the internet speed | Listener App | Audio Engine |
| Player (steps 5, 6): load in advance, decode, volume adjustment, continue after short cuts | Listener App | Audio Engine |
| Player (steps 5, 6): playback controls | Listener App | Player Screen |
| Play statistics (step 7): save each play | Streaming Service, Play History Database | Playback Client, Playback API, Play History Recorder |
| Play statistics (step 7): count a play after 30 s, update play counts | Streaming Service, Catalogue Database | Play Counter |
| Play statistics (step 7): send play counts to the search | Catalogue Sync Worker | Catalogue Change Detector, Index Updater |

Lucid diagrams: [C4 model (Lucidchart, pages 3 to 16)](https://lucid.app/lucidchart/8a13cb37-50fd-452a-9b3b-f8d91db97765/view)

### Deployment

#### Production

![C4 Deployment - Production](data/c4_deployment_production.png)

Technologies (open source and not tied to one cloud provider):

| Element | Technology | Why |
| --- | --- | --- |
| Services | Docker containers on **Kubernetes** | Autoscaling, restart after a failure, standard for containers |
| Catalogue Database | **PostgreSQL** (managed), primary + 1 read replica | The data is very related (song → album → artist); the replica takes the read load |
| Search Index | **Elasticsearch**, cluster of 3 nodes | Full-text search with spelling mistakes, suggestions and ranking; keeps working if one node fails |
| Processing Queue | **RabbitMQ** | Task queue: each upload is processed by one worker, with acknowledgement and retry |
| File Storage | **S3-compatible object storage** | Standard for large files; the CDN can read from it directly |
| Audit Log, Search Log, Play History | **PostgreSQL** (managed) | One database technology for the whole system; Play History could move to a column database if the volume grows a lot |
| Load balancer, CDN | Provided by the cloud provider | Not tied to one provider |

- The listener app runs on the listener's device (web browser, iOS or Android), the artist portal in the artist's browser.
- All requests go through a **load balancer** (HTTPS) to the services in a **container cluster** (Kubernetes) in one cloud region.
- Number of instances:
  - Song Management Service: 2 (enough for uploads, and one can fail).
  - Search Service and Streaming Service: N, with **autoscaling** on the search and play load.
  - Media Processing Worker: N, scaled on the length of the Processing Queue.
  - Catalogue Sync Worker: **exactly 1**, so each change is added to the index only once.
- The data is in **managed services** of the cloud provider. The Catalogue Database has a read replica, and the
  Search Index runs on 3 nodes so that search keeps working if one node fails.
- The audio is sent by a **CDN** close to the listeners; it gets the files from the File Storage.

#### Development

![C4 Deployment - Development](data/c4_deployment_development.png)

- Everything runs on the developer's computer with **Docker Compose**: one instance of each service and the same
  technologies in local containers (PostgreSQL, Elasticsearch with 1 node, RabbitMQ, and MinIO instead of S3), with test data.
- There is no CDN: the listener app downloads the audio directly from the local File Storage.
- User Accounts is replaced by a **mock** with fake users and roles.

### Dynamic views

One dynamic view per core feature, at container level. The numbers give the order of the steps.
Dashed arrows are responses to an earlier request.

#### Song Upload

![C4 Dynamic - Song Upload](data/c4_dynamic_upload.png)

1. The artist uploads a song in the Artist Portal.
2. The Artist Portal sends the files and the song information to the Song Management Service.
3. The Song Management Service checks with User Accounts that the user is an artist.
4. It saves the original files in the File Storage.
5. It saves the song information in the Catalogue Database with the status "processing".
6. It puts the upload (a reference, not the files) in the Processing Queue.
7. The Processing Queue sends the upload to a Media Processing Worker.
8. The worker reads the original files, converts the audio, resizes the cover and saves the results in the File Storage.
9. The worker reports the end of processing and the volume adjustment to the Song Management Service.
10. The Song Management Service sets the song status to "published" in the Catalogue Database.
11. It records the upload in the Audit Log Database.
12. The Artist Portal asks the Song Management Service for the upload status (published or failed) and shows it to the artist.
13. Later, the Catalogue Sync Worker detects the new song in the Catalogue Database.
14. It adds the song to the Search Index, so listeners can find it.

#### Catalogue Search

![C4 Dynamic - Catalogue Search](data/c4_dynamic_search.png)

1. The listener types a search text in the Listener App.
2. The Listener App sends the search text to the Search Service (suggestions while typing).
3. The Search Service finds matches in the Search Index (with spelling mistakes), orders and groups them.
4. The Search Service returns the results (songs, artists, albums) to the Listener App, which shows them.
5. The listener chooses a result.
6. The Listener App sends the chosen result to the Search Service.
7. The Search Service records the search and the choice in the Search Log Database.

#### Audio Streaming

![C4 Dynamic - Audio Streaming](data/c4_dynamic_streaming.png)

1. The listener presses play in the Listener App.
2. The Listener App asks the Streaming Service for an audio link.
3. The Streaming Service checks the login with User Accounts.
4. It checks in the Catalogue Database that the song is available in the listener's country.
5. It finds the audio files in the File Storage and creates a temporary, signed link.
6. It returns the signed audio link to the Listener App.
7. The Listener App downloads the audio in small parts from the Audio Delivery Network (CDN).
8. Only on a cache miss, the CDN gets the parts from the File Storage.
9. The Listener App reports the play to the Streaming Service.
10. The Streaming Service saves the play in the Play History Database.
11. After 30 seconds of listening, it updates the play count in the Catalogue Database.

