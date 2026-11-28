# projects.github.io
Welcome to my personal project portfolio! Here you will find a range of all the relevant programming projects I have done over the course of my uni degree (at UNSW) and in my work placements/jobs. This is not to say that these were the only projects I did. Rather, these were all the most industry-relevant, high-scoring projects.

Also [check out my portfolio website!](https://aidantze.netlify.app/) It was initially made using raw HTML/CSS in 2023, but was revamped completely in 2025 using React.js and tailwind.css.

Contents (organised by category): 
- [Passion Projects](#passion-projects)
  - [SelahSearch](#selahsearch) - NLP Worker and API Gateway
- [Work Experiences](#work-experience)
  - [Bamlabs](#bamlabs) - AI GTM Engineering
  - [CBA](#commbank) - Software Internship
- [Thesis Projects](#thesis-projects)
  - [Crescendo](#crescendo) - Orchestra & Choir VR Immersive Experience
- [Large-Scale Software Engineering Projects](#software-engineering)
  - [Advanced DevOps Workshop](#seng3011) - KeyTrend devops webservice and microservice API
  - [Requirements and Design Workshop](#seng2021) - ei-ei software design webservice and microservice API
- [AI and Data Analytics Projects](#artificial-intelligence-and-data-analytics)
  - [Financial (Crypto) Market Data Analysis](#fins3645) - TILT.ai cryto market sentiment analysis app
  - [Computer Vision Workshop](#comp9517) - Agropest computer vision analysis report
  - [Data Services Engineering](#comp9321) - Deutsche-Bahn RESTful API and machine learning project
  - [YarnLink](#yarnlink) - Indigenous Mental Health Chatbot
- [Database Systems and Computer Networks Projects](#database-systems-and-computer-networks)
  - [Computer Networks and Applications](#comp3331) - SockForums UDP/TCP terminal application
  - [Toolkit for Finance](#fins3646) - Event Study
  - [Database Systems](#comp3311) - Pokemon Database
- [Advanced Programming and Design Projects](#advanced-programming-and-design)
  - [Web Frontend Programming](#comp6080) - presto and qanda web apps
  - [Solving Modern Programming Problems with Rust](#comp6991) - plaza and ortalab Rust projects
  - [Advanced c++ Programming](#comp6771) - General directed weighted graph
  - [Software Formal Verification Workshop](#seng2011) - Dutch-Flag Sort formal verification
  - [Object-Oriented Programming](#comp2511) - Dungeon-crawler game analysis

> Last updated: 18/9/26

## Passion Projects

### SelahSearch
NLP Worker and API Gateway

> Dec 2025 (and ongoing)

> [!IMPORTANT]
> This project is very relevant for industry work! Specifically in AI (NLP)

> [!NOTE]
> This project is my individual passion project!

**_SelahSearch_** is an AI-powered microservice designed to be an example of how modern-day AI technologies can transform how local Christian churches operate. It uses Natural Language Processing to compute vector values for matching inputted bible passages with worship song lyrics via a list of theological themes, designed to be a tool to assist worship leaders with choosing relevant songs for their services. It consists an NLP worker, handling the main NLP vector matching logic that is usually performance intensive and requiring slow starts after periods of inactivity, which was deployed to Hugging Face. And an API Gateway, handling all database management and API request/response logic, which was deployed to Render. 

Work is currently underway to turn this single API into a powerful microservice with many more usecases, such as getting songs that match a theme for use in topical sermons, migration to a query string to handle multiple passages at once, and compatibility with different song lists for use by different churches. This would also likely include a nice frontend for public use. 

This project is currently deployed in a dev build but cannot be deployed to production unless a license to use copyrighted lyrics is acquired.

---

## Work Experience

### Bamlabs
AI GTM Engineer, building workflow automation tools and lead lists

> Aug 2026 - Dec 2026

> [!IMPORTANT]
> This work experience is very relevant for industry work! Specifically in AI (GTM)

> [!NOTE]
> This summarises all project work I have done for this company

I currently (until Dec) work at Bamlabs, an AI Go-To-Market (GTM) Engineering startup focused on embedding into other startups, working with them to deliver AI tools as a service so companies can focus more on their sales closures. I build internal agents that help automate company workflows such as Lead List building, TAM analyses, email/mobile backfill, company and people search, RAG and web scraping. I used these along with Clay/Deepline/Firmable MCP/CLI integrations and a custom API I helped build for PMS-detection and DNC-washing, to accelerate same-day lead-list delivery and TAM analysis for clients. Plus, I migrated legacy CSV logs to Supabase, which involved creating the schemas, running automated tests and revamping the company's time tracker app (Swift + data pipelines sending info to Linear and Slack) for  accurate and reliable logging and alerting of tasks. Other tasks I did include cleaning GitHub repos and shared drives, and performing some research building reports to help identify more client connections.

I learnt how the startup ecosystem is so much different to the big corps, with their fast-paced constantly-changing tech environment. I've learnt the importance of using Claude efficiently but carefully, to deliver client requests quickly but properly, acknowledging the benefits and flaws with the approach, and problem solving to find cheaper or more effective alternates that give me a wider data pool (e.g. different data providers) or accurate results (e.g. linkedIn URLs that actually exist). 

*Due to company confidentiality agreements, I am unable to share any screenshots or specifics of the work I did.*


### Commbank
Software Engineering Intern, managing APIs and migrating observability systems

> Jul 2024 - Jan 2025

> [!IMPORTANT]
> This work experience is very relevant for industry work! Specifically in software engineering

> [!NOTE]
> This summarises all project work I have done for this company

I did a software engineering internship for 6 months at Commbank, where I was placed in a team in Home Buying managing secure APIs surrounding the bank's mortgage insurance. I started in frontend engineering, building a new management portal interface for internal staff only. I helped write tests and maintain some internal data APIs querying from MongoDB, even going so far as to deploy one for the first time to TeamCity and AWS. On top of my learnings in cloud deployments, I took responsibility to migrate the team's systems to a new observability stack (Grafana Labs + Observe + PagerDuty) as part of a company wide initiative, running demonstrates with similar teams near to mine on how they can use the new platforms. I also wrote Jira tasks, organising the team's Jira board, maintained GitHub CI/CD pipelines, and delivered a wellness presentation to my Chapter. 

I learnt what it meant to take responsibility for my own tasks, adapting a growth mindset to learn new skills with different tech stacks and systems quickly, sharing my knowledge with others who do similar work, and networking and connecting with people of different cultures, especially since most of my team were based in India. 

*Due to company confidentiality agreements, I am unable to share any screenshots or specifics of the work I did.*

---

## Thesis Projects

### Crescendo
Honours Project - Orchestra & Choir VR Immersive Experience

> Sept 2025 - Aug 2026

> [!IMPORTANT]
> This work experience is very relevant for industry work! Specifically in VR development

> [!NOTE]
> This summarises all project work I have done for this thesis project

<details>
  <summary><mark>Keywords</mark></summary>
  Virtual Reality, VR Development, Unity, Unity Engine, Meta Quest, Meta Quest 2, Meta Quest 3, Meta Quest Pro, Standalone VR, Head-Mounted Display, HMD, Immersive Technology, Classical Music, Orchestra, Choir, Spatial Computing, Immersive Experience, Virtual Concert Hall, Content Authoring, Interactive Storytelling, Scene Composition, Prefab Variant Management, Asset Bundles, Addressables, Ray Casting, Physics Raycasting, Pointer Interactor, UI Interaction, Spatial Raycasting, Gaze Interaction, Object Selection, VR Presence, Sense of Presence, Immersion, Human-Computer Interaction, HCI, Spatial Perception, Embodiment, User Agency, Comfort Settings, Locomotion, Teleportation, Motion Sickness Mitigation, Unity Timelines, Timeline Asset, Playable API, Narrative Orchestration, Cue Synchronization, Audio-Visual Sync, Cutscene Design, Event Markers, Data-Oriented Technology Stack, DOTS, Data-Oriented Programming, Entity Component System, ECS, C# Job System, Burst Compiler, High-Performance C#, Audio Spectrum Data, Fast Fourier Transform, FFT, Audio Signal Processing, Audio Analysis, Spatial Audio, HRTF, Ambisonics, 3D Sound Localization, Dynamic Audio Visualisers, Frequency Bands, Audio Reactive Visuals, Peak Detection, Mesh Rendering, Skinned Mesh Renderer, Static Mesh Batching, Shader Graph, VFX Graph, Visual Effect Graph, Particle Systems, Custom Shaders, Universal Render Pipeline, URP, Dynamic Lighting, Lightmapping, Occlusion Culling, Performance Optimisation, Frame Rate Target, 72FPS, 90FPS, Render Thread Optimisation, Draw Call Reduction, Dynamic Batching, GPU Instancing, Profiling, Unity Profiler, Frame Debugger, OVR Metrics Tool, Memory Management, GC Allocation Reduction.
</details>

For a whole year, I did my thesis on something fun and exciting, one that mixes my skills in software engineering with my passions in classical music. Crescendo aims to bring classical music performed by UNSW's ensembles (managed by the MPU) to a whole new medium, bring accessibility and immersion to more users in the UNSW community. The UNSW Media & Immersive Team organised 3 recordings from the UNSW Orchestra and Choir for exclusive use in this application, and an interesting experience involving giant floating cubes of projections of the orchestra and choir was made. The problem was, the existing project had not reached its full potential and the vision originally realised by the stakeholders, the MPU. Content authoring became extremely tedious, quick onboarding of new recordings became impossible, and smooth performance was never achieved, due to Meta Quest headsets' hardware limits and excessive use of Bloom. Only 1 recording was properly implemented. 

My contribution basically transformed the old project into something completely new, then was transformed again after we realised the previous transformation didn't work and new learnings were discovered. The immersive experience is now captured on a single screen with an abstract movie-theatre environment surrounding the user, which includes an animated audience. Sound and visuals combine to emulate the concert theatre experience, with a voxel cube canopy surrounding the screen with floating cubes and intriguing colour changes. Visualiser bars raise and lower along the walls, and lights fly past the stage along the walls. Particle effects and user interactions were also added for additional immersion and interest. 4 recordings now exist, including one from another ensemble (the UNSW Wind Symphony), with the newer recordings being onboarded within a day and documented for future developers. This necessitated additional audio processing and balancing for maximum listening comfort. Finally, a month was spent on performance optimisations, which yielded a consistent 60FPS across the whole experience.

This project was all about enhancing musical interest beyond the limits of audio. It aims to create engagement and immersion without hindering on musical integrity. The challenges presented by the stakeholders meant overly ambitious ideas (like conducting rhythm games and adaptive mixed-reality thematic environments) were way beyond current scope. It became more of a design than a technical project, as the cohesion of different visual elements in the scene had to be spot on. I have learnt so much about the quirks of VR development in Unity 6, the difference between web and VR builds in terms of performance and intractability, and the importance of experimentation with design: there were so many unknowns with the project, so just getting hands-on building this was the best way for us to learn what works and what doesn't. 

<img width="918" height="430" alt="theatreScene5" src="https://github.com/user-attachments/assets/df4054e0-1db3-4af4-8942-ecef7e382f6e" />

*img: screenshot of new scene with a person object in foreground*

<img width="1388" height="646" alt="voxelCanopy3" src="https://github.com/user-attachments/assets/5ff10da9-c80d-4378-9a31-008ba1604ea2" />

*img: screenshot of the screen, canopy and surrounding effects from user's perspective in VR*

<img width="711" height="424" alt="Screenshot 2026-07-21 at 15 18 52" src="https://github.com/user-attachments/assets/ef02a89e-c750-42e6-a446-ef0004e66571" />

*img: screenshot of UI for song selection in VR*

**You can find my final thesis report located in the thesis folder**


---

## Software Engineering

### seng3011
Software DevOps Workshop

> Feb - Apr 2025

> [!IMPORTANT]
> This project is very relevant for industry work! Specifically in software engineering

<details>
  <summary><mark>Keywords</mark></summary>
  Software Engineering, DevOps, Natural Language Processing, NLP, Keyword Extraction, Information Retrieval, TextRank, Named Entity Recognition, NER, Tokenization, Lemmatization, API, RESTful API, Web Services, JSON, API Documentation, Swagger, OpenAPI, Authentication, Authorization, JWT, CORS, MongoDB, AWS DynamoDB, Document Database, MongoDB Atlas, Query Optimization, AWS, Amazon Web Services, EC2, ECR, ECS, S3, Lambda, API Gateway, Cloud Computing, Serverless, Infrastructure as Code, Terraform, Render, Render Deployment, Web Service Hosting, Managed Databases, SaaS, Observability, Monitoring, Logging, Tracing, Metrics, CloudWatch, OpenTelemetry, Error Tracking, Performance Monitoring, Health Checks, GitHub, Version Control, Git, Repository Management, Pull Requests, Code Reviews, GitHub Actions, CI/CD, Continuous Integration, Continuous Deployment, Automated Testing, Pipeline Orchestration, Deployment Pipelines, Frontend, User Interface, UI, Frontend Integration, API Consumption, State Management, Environment Variables, Jira, Issue Tracking, Project Management, Backlog, Agile, Scrum, Sprints, Stand-ups, Retrospectives, Story Points, User Stories, Epic, Burndown Charts, DevSecOps, Containerization, Docker, Orchestration, Microservices, Scalability, High Availability, Technical Documentation, Software Development Life Cycle, SDLC.
</details>

This course was an entire workshop focusing on DevOps practices, such as continuous integration, delivery and deployment, containerisation, testing practices, and site reliability monitoring/observability.

I led a 5-member software team where the group built **_KeyTrend_**, a news keyword microservice designed to enhance news article fetching from multiple data sources, including NewsAPI and the Australian Financial Review, and use AI insights to extract relevant keywords, summarise articles and visualise keyword usage in articles over time. We had to pitch the project to a live panel of stakeholders, and demonstrate the behaviour of the deployed service.

My role in the project was very substantial. I configured all of the github repo's ci/cd pipeline, deployed to Render, build the service's Swagger documentation and managed all Jira tasks, plus a few backend routes and frontend service layer integrations. *Note that the deployed frontend and backend have been suspended to minimise costs.*

**Links**
- [KeyTrend deployed frontend](https://keytrend.onrender.com)
- [KeyTrend API backend](https://keytrend-api.onrender.com)
- [Swagger OpenAPI documentation](https://app.swaggerhub.com/apis-docs/aidan-bbf/KeyTrend/1.0.0#/)

#### SENG3011_H17A_OMEGA-nodeapp

> [!NOTE]
> This project is a group collaboration!

Microservice API built using express.js. Connects to MongoDB Atlas instance which stores news articles and fetches them in real-time (approx. once a day). This API was managed using GitHub, with a ci/cd pipeline that performs status checks and generates test and coverage reports with AI summaries to inform developers which files are not covered or which tests are failing. It was deployed using Render, with GitHub actions that automatically push code to Render, and Swagger OpenAPI documentation configured for the deployed environment. 

The microservice also uses a number of external APIs. It fetches from NewsAPI and AFR dataset API. It uses Gemini to extract keywords from articles, and natural to perform the same action if Gemini quota is reached. Plans to also use Gemini for article summarisation did not get implemented in time, due to budget issues. 

The microservice API was also used by 3 other groups in the course, making it robust and useful for integrating with external services.

<img width="932" alt="Screenshot 2025-04-04 at 13 59 06" src="https://github.com/user-attachments/assets/d5c29887-4ea1-4d76-80b1-2ce098a65f49" />

*img: screenshot of github pull request with status checks all passing*

<img width="1301" alt="Screenshot 2025-04-29 at 12 04 23" src="https://github.com/user-attachments/assets/f098e8b2-1e12-46fb-81f0-1d0e60f29a40" />

*img: screenshot of Swagger OpenAPI documentation for deployed backend*

<img width="1088" alt="Screenshot 2025-04-29 at 14 29 48" src="https://github.com/user-attachments/assets/00b3bec5-9489-470e-82de-4365f4b82929" />

*img: screenshot of Swagger healthcheck route returning "alive" status in deployed backend*

#### SENG3011_H17A_OMEGA-web-app

> [!NOTE]
> This project is a group collaboration!

Web service for users to fetch articles, extract keywords from articles, visualise keyword usage in articles over time on a live graph, and keep up with keyword trends. This service was built using React.js, with axios library used to manage the service layer, which calls the backend. The service was managed, documented and deployed using the same industry-grade tools as the microservice API. 

<img width="1203" alt="Screenshot 2025-04-18 at 14 33 10" src="https://github.com/user-attachments/assets/e18c8fb1-d4e7-4df7-ae32-833a6542f333" />

*img: screenshot of frontend displaying extracted keywords from backend route via service layer*

<img width="1347" alt="Screenshot 2025-04-24 at 14 47 31" src="https://github.com/user-attachments/assets/2ef19b8f-55bc-4340-8047-5d44c2660a81" />

*img: screenshot of frontend displaying current trending keywords and graphs from backend route via service layer*

<img width="1272" alt="Screenshot 2025-04-29 at 15 17 45" src="https://github.com/user-attachments/assets/83509ee9-a9c5-4302-81e2-3c6a6e69730f" />

*img: screenshot of Render logs for deployed frontend*


### seng2021
Software Requirements and Design Workshop

> Feb - Apr 2023

> [!IMPORTANT]
> This project is very relevant for industry work! Specifically in software engineering

<details>
  <summary><mark>Keywords</mark></summary>
  Software Engineering, Microservices Architecture, Storage Microservice, PostgreSQL, Relational Database Management System, RDBMS, SQL, Database Schema Design, ACID Properties, Database Transactions, Indexing, Query Optimization, Connection Pooling, Database Migrations, Web API, RESTful API, CRUD Operations, Request-Response Lifecycle, Authentication, Authorization, JWT, Data Persistence, Storage Management, AWS, Amazon Web Services, AWS Elastic Beanstalk, SaaS, Environment Configuration, Swagger, OpenAPI Specification, API Documentation, Postman, API Testing, Testing, Unit Testing, Integration Testing, End-to-End Testing, Jest, Supertest, Mocking, Test Coverage, Regression Testing, GitHub, Version Control, Git, Branching Strategies, Pull Requests, Code Reviews, GitHub Actions, CI/CD, Continuous Integration, Continuous Deployment, Frontend, User Interface, UI, API Consumption, File Upload, PDF Generation, Digital Signatures, Data Encryption, Jira, Issue Tracking, Project Management, Bug Tracking, Backlog, Agile, Scrum, Sprints, Stand-ups, Retrospectives, Story Points, User Stories, Epic, SDLC, Software Development Life Cycle, Microservice Communication, Service Discovery.
</details>

This course was an entire workshop focusing on requirements and design in API development. 

I led a 5-member software team, where the group built **_ei-ei_**, an e-invoicing web service and storage API deployed using AWS and swagger to be used by other groups. My role in the service was in some backend routes, and most frontend component designs, as well as managing Jira tasks. 

#### se2021-23t1-einvoicing-api-h10a-brownie-storage-api

> [!NOTE]
> This project is a group collaboration!

API which uses PostgreSQL to store relevant e-invoicing data in a storage API. This API was managed using GitHub, documented on Swagger and deployed using AWS Elastic Beanstalk. The storage API was the most popular in terms of usage by other groups in the course, compared to other storage APIs.

#### se2021-23t1-einvoicing-frontend-h10a-brownie-storage-api

> [!NOTE]
> This project is a group collaboration!

Web service for users to create, manage and send invoices to other users easily and securely. The focus of the web service was on accessibility for visually impaired users (inspired by a true story of a blind accountant). The web services was also managed, documented and deployed using the same industry-grade services as the storage API. My main contribution was in design and development of the frontend, as well as pitching our services to a live panel of stakeholders.

![IMG_0045](https://github.com/aidantze/projects.github.io/assets/122945487/e97c0226-3035-4179-a284-82cb98e34285)

*img: prototype design of the frontend web service*

<img width="1364" alt="Screen_Shot_2023-04-19_at_20 09 42" src="https://github.com/aidantze/projects.github.io/assets/122945487/0efcb190-7ac3-464d-a8d7-d162ebc31da1">

*img: implementation of the frontend web service, with many bugs and UI issues to be fixed. At this stage, testing the backend APIs were the priority*

[Back to Top](#projects.github.io)

---

## Artificial Intelligence and Data Analytics

### fins3645
Crypto Market Data Design and Analysis

> Jun - Aug 2025

> [!IMPORTANT]
> This project is very relevant for industry work! Specifically in data analytics and AI (ML, NLP)

<details>
  <summary><mark>Keywords</mark></summary>
  Fintech, Cryptocurrency, Crypto Market Analysis, OHLCV, Time-Series Data, Market Data Ingestion, Linear Regression, OLS, Ridge, Gradient Boosting, Ensemble Methods, Predictive Analytics, Feature Engineering, Moving Averages, Technical Analysis, Sentiment Analysis, VADER Sentiment Analysis, Natural Language Processing, NLP, News Analytics, News Scraping, Sentiment Scoring, Text Preprocessing, Lexicon-based Sentiment, Prompt Engineering, Large Language Models, LLMs, Prompt Optimization, System Prompts, Context Window Management, Hallucination Mitigation, Data Factory Floor, ETL Pipelines, Data Orchestration, Data Ingestion, Real-time Streaming, WebSockets, HuggingFace, CoinDesk, CryptoCompare, API, Backend Development, Python, NumPy, Pandas, Scikit-learn, Frontend Development, React.js, Data Visualization, Financial Dashboards, State Management, Netlify, Cloud, High-Frequency Data, Data Cleaning, Outlier Detection, Artificial Intelligence, Machine Learning, Model Deployment, MLOps, Performance Metrics, Mean Squared Error, MSE, R-squared, Hyperparameter Tuning, Cross-Validation, Fintech Innovation, Portfolio Optimisation, Trading Algorithms, Risk Management, Quantitative Analysis, Data Analytics, Software Engineering.
</details>

This course was an entire workshop focusing on the 4 stages of the Data Factory Floor, for data analytics for financial markets, specifically, cryptocurrency markets.

This individual project involved the creation of **_Tilt.ai_**, a crypto investment trading platform to visualise the results of data analysis of crypto markets. The service retrieves both daily OHLCV (open, high, low, close, volume) price data, and news articles from CryptoCompare (accessed via the CoinDesk API), performs feature engineering and data cleaning, then uses VADER and Hugging Face AI models for news sentiment scoring and merges these with OHLCV features, before running regression models (such as OLS, Ridge and GradientBoostingRegressor) to determine optimial portfolio weights. All of the above was done using Python. Finally, the data visualisations are presented in a visually appealing user interface, which was developed using React.js and deployed using Netlify.

Uniquely, this was the only course I've done which encourages use of generative AI as a data analytics and frontend development assistant. The course emphasised the importance of prompt engineering to prevent hallucinations from the LLMs. It was not used to generate all parts of the project, but its uses has been acknowledged in the project report.

**Links**
- [Tilt.ai deployed frontend](https://eloquent-sprinkles-0ad32e.netlify.app/)
- [Tilt.ai project github repo](https://github.com/aidantze/tilt.ai)

<img width="740" height="542" alt="Screenshot 2025-08-12 at 14 12 18" src="https://github.com/user-attachments/assets/f3323f9a-8f0a-4f42-9a8a-59517de4056f" />

*img: screenshot of code which passes text into Hugging Face for sentiment scoring*

<img width="1303" height="807" alt="Screenshot 2025-08-12 at 14 14 30" src="https://github.com/user-attachments/assets/3a8228b3-fd22-4b03-8bac-912c6ab409ed" />

*img: screenshot of frontend Home Page where users would first land*

<img width="1275" height="770" alt="Screenshot 2025-08-12 at 14 14 12" src="https://github.com/user-attachments/assets/67d3624a-9b2c-4057-a558-770f7fd9b89b" />

*img: screenshot of frontend Dashboard page showcasing all the data visualisastions*


### comp9517
Computer Vision Workshop

> Sept - Nov 2025

> [!IMPORTANT]
> This project is very relevant for industry work! Specifically in AI (computer vision)

> [!NOTE]
> This project is a group collaboration!

<details>
  <summary><mark>Keywords</mark></summary>
  Computer Vision, Image Processing, Object Detection, Image Segmentation, Semantic Segmentation, Instance Segmentation, Panoptic Segmentation, Data Augmentation, Geometric Transformations, Color Space Transformations, Random Cropping, Flipping, Rotation, Translation, Shearing, Zooming, Noise Injection, Gaussian Noise, Salt-and-Pepper Noise, Image Filtering, Linear Filters, Non-linear Filters, Convolution, Kernel, Blurring, Smoothing Filters, Median Filter, Gaussian Blur, Bilateral Filter, Sharpening Filters, Edge Detection, Prewitt Operator, Laplacian of Gaussian, Morphological Operations, Erosion, Dilation, Opening, Closing, Feature Extraction, SIFT, FAST, HOG, Bag-of-Words, Visual Vocabulary, AI, Deep Learning, Machine Learning, Neural Networks, Convolutional Neural Networks, CNN, LeNet, AlexNet, ResNet, EfficientNet, Transfer Learning, Fine-Tuning, Pre-trained Models, YOLO, YOLOv8, Single Shot Detector, SSD, Faster R-CNN, Mask R-CNN, Anchor Boxes, Non-Maximum Suppression, Intersection over Union, IoU, Mean Average Precision, mAP, Boundary Box Regression, Image Classification, Pattern Recognition, Feature Matching, Depth Estimation, Optical Flow, Motion Analysis, Generative Adversarial Networks, GANs, Vision Transformers, ViT, Swin Transformer, Bounding Boxes, Segmentation Masks, Keypoint Detection, Pose Estimation, Face Recognition, Landmark Detection, Video Analysis, Action Recognition, Object Tracking, Multi-Object Tracking, OpenCV, TensorFlow, PyTorch, Keras, Scikit-image, GPU Upscaling, Real-time Processing, Image Datasets, ImageNet, MNIST, CIFAR, Performance Metrics, Accuracy, Precision, Recall, F1 Score, Confusion Matrix, Data Preprocessing, Normalization, Standardization.
</details>

This group project involved collaborating in a 5-member deep learning computer vision analytics team to produce **_Agropest_** (formerly _pesta-la-vista_), an investigation into the use of image classification and object detection for pest control in agriculture. The study involved extensive research and testing, as well as a presentation and a report which involved a formal literature review, methods and discussion. Regarding the codebase, it involved all 5 members taking their own exploratory pathways which analyse the effectiveness of two deep learning strategies: YOLOv8 with mosaic augumentation, and R-CNN with Bag-Of-Words segmentation.

My contribution was in analysing how the YOLO model performs against different forms of noise and resolutions (data augumentations), which in practice allows for more robust performance against corrupted images. Google Colab was used to run the code with advanced GPUs. The conclusion from the study saw an image size of 256x256 was most optimal for the model, and struggles the most against salt and pepper noise. My contribution also involved setting up some basic performance metrics to analyse the effectiveness of the model, such as Mean Average Precision (mAP) and Intersection over Union (IoU). Others in the group investigated fine tuning hyperparameters and doing mosaic analysis, a different aspect of data augumentation, and these results were combined to determine the most optimal, robust parameters for the model in classifying and detecting pests.

I learnt what it means to have a "good" model that can classify and detect various objects in images, and why it's so important to have such a robust model which can handle various forms of augumentation that represents possible anomalies in the real world.

**Links**
- [AgroPest github repo](https://github.com/aidantze/pesta-la-vista/)

<img width="817" height="716" alt="Screenshot 2025-12-25 at 19 10 33" src="https://github.com/user-attachments/assets/fa87d849-1234-47fd-9ddd-0a7c7a04d9ae" />

*img: screenshot of code that I wrote which analyses the effectiveness of YOLO against different types of noise and filters*

<img width="1180" height="664" alt="Screenshot 2025-12-25 at 19 13 35" src="https://github.com/user-attachments/assets/352db123-0db9-4184-bb60-6bbe669a3e20" />

*img: powerpoint slide summarising the key results of the YOLO model, specifically noise and resolution augumentation results*


### comp9321
Data Services Engineering

> Feb - Apr 2024

<details>
  <summary><mark>Keywords</mark></summary>
  Data Services Engineering, Artificial Intelligence, Machine Learning, Linear regression, Random Forest, Lasso, Gradient Boosting, Ensemble Methods, Classiciation, Logistic Regression, Performance Metrics, F1-Score, Mean Squared Error, MSE, R-squared, Hyperparameter Tuning, Cross-Validation, Data Analytics, API, RESTful API, CRUD Operations, Request-Response Lifecycle, Swagger, OpenAPI Specification, API Documentation, Postman, API Testing, Testing, Integration Testing, Gemini, Prompt Engineering, Large Language Models, LLMs, Backend Development, Python, Flask, NumPy, Pandas, Pandas Dataframes, Scikit-learn, Data Preprocessing, Feature Engineering, Technical Analysis, Data Visualisation, Data Ingestion, Data Orchestration, ETL Pipelines, SQLite, PLpgSQL, CSV, Data Collection, High-Frequency Data, Data Cleaning, Outlier Detection, SaaS
</details>

#### ass3 - Machine Learning

> [!IMPORTANT]
> This project is very relevant for industry work! Specifically in AI (ML)

This machine learning assignment does 2 things:
1. Predicts the age of a policyholder in a car insurance company using a regression model. This model aims to reduce mean squared error
2. Predicts if a policyholder in a car insurance company will lodge a claim using a classification model. This model aims to maximise F1-score while reducing overfitting

<img width="655" alt="Screen Shot 2024-06-01 at 21 16 23" src="https://github.com/aidantze/projects.github.io/assets/122945487/0874eb12-3ec5-47d5-8ac2-4b7eed58bb6b">

*img: code screenshot of testing different models for regression*

#### ass2 - RESTful API

> [!IMPORTANT]
> This project is very relevant for industry work! Specifically in software engineering

> [!NOTE]
> This project is one of my most favourite assignments I've ever done!

Created a RESTful API which extracts relevant data from the Deutsche Bahn (German high speed train network) database and uses Google Gemini to create a tourism guide. The API contains the following features, all polished with endpoints and swaggerdoc adhering to RESTful API Design guidelines:
- Create and edit stops
- Get info about a stop
- Edit a stop
- Delete a stop
- Get operator profiles
- Get guide

This Data Service stores all data in an SQLite database, querying when necessary.

**Links**
[deutsche-bahn github repo](https://github.com/aidantze/deutsche-bahn).

<img width="688" alt="Screen Shot 2024-06-01 at 21 15 28" src="https://github.com/aidantze/projects.github.io/assets/122945487/56bec5f5-c437-47fd-a7fc-c9588c4186b5">

*img: code screenshot of update stop endpoint*

<img width="1353" alt="Screen Shot 2024-04-06 at 14 21 08" src="https://github.com/aidantze/projects.github.io/assets/122945487/e854ae7f-a378-48f2-ac4d-23ea2592ce1a">

*img: swagger doc of my entire RESTful API*

#### ass1 - Data Cleansing, Manipulation, Visualisation
Extracts data from a csv file, stores such info in python dataframes, cleans and manipulates data according to a set of criteria, and visualises the data according to most relevant and informative attributes. 

<img width="593" alt="Screen Shot 2024-06-01 at 21 19 13" src="https://github.com/aidantze/projects.github.io/assets/122945487/1c25ebc8-688f-489f-b81d-bb737d0a2f1d">

*img: code screenshot of one of the subplots for data visualisation*

![z5360925-Q12](https://github.com/aidantze/projects.github.io/assets/122945487/1f0549c4-d51a-4bc7-916a-39e536011940)

*img: visualisation of data summary after data cleansing and manipulation*


### YarnLink
Indigenous Mental Health Chatbot for Rural Australia

> Aug - Sept 2025

> [!IMPORTANT]
> This project was featured in a Society Competition Showcase!

> [!NOTE]
> This project is a group collaboration!

This group project involved collaborating in a 3-member team to produce **_YarnLink_** (formerly _The Quiet Billabong_), a mental health chatbot designed for Indigenous Australians. This was made in response to the shocking statistic that one in three (30%) Indigenous Australian adults experienced high or very high psychological distress in 2022–23. 

My contribution was in the technical feasibility and architecture sections of the showcase presentation, but more significantly the creation of this prototype. This website sends requests passed in as prompts to _Algonova_ (a backend API), where the Gemini API (ideally commercially this would be its own generative AI model specially trained for this purpose) generates responses to the prompt it is given. Each message is prepended with a crucially important protocol string that contextualises the model for every input, allowing it to handle malicious or abusive text, and answer all prompts calmly with a dreamtime storytelling mindset (hence the word yarn), in order to appropriately assist in providing mental health advice and solutions to Indigenous Australians using the product. The response is then sent back to the website to display to the user.

Quite impressively, the entire application, both the API and the website, was put together within 1 day! It was deployed on Railway for the duration of the competition showcase, but *due to the 30 day free trial, has been suspended to minimise costs.*

**Links**
- [YarnLink frontend github repo](https://github.com/aidantze/The-Quiet-Billabong)
- [Algonova backend github repo](https://github.com/aidantze/algonova)

<img width="1512" height="822" alt="Screenshot 2025-11-26 at 21 32 59" src="https://github.com/user-attachments/assets/9ca13dcb-8477-4a81-989f-76fc13dd775e" />

*img: main page website design for YarnLink*

<img width="1512" height="822" alt="Screenshot 2025-11-26 at 21 35 00" src="https://github.com/user-attachments/assets/460537a9-2963-4158-8b26-3eae7a27ac38" />

*img: sample response displayed in the website from the backend API*


### comp3411
Artificial Intelligence Fundamentals

> Feb - Apr 2024

#### ass2 - Search Algorithms Report
Report which analyses different search algorithms, including heuristic path search evaluation and alpha-beta pruning for 2-player game simulation.

#### ass1 - Constraint Satisfaction Agent
Uses constraint satisfaction to play a modified game of Hashiwokakero: placement of bridges between adjacent islands which must satisfy the number on the island. The algorithm uses forward checking and combinatorics to try all possible combinations of bridge placements at any given island before moving to the next island, and checks if all constraints are satisfied before terminating. 

Different characters correspond to a different number of bridges between island numbers, and no bridge can cross over another bridge:

| Symbol   | Description                          |
| -------- | ------------------------------------ |
| **\-**   | 1 horizontal bridge                  |
| **=**    | 2 horizontal bridges                 |
| **E**    | 3 horizontal bridges                 |
| **\|**   | 1 vertical bridge                    |
| **"**    | 2 vertical bridges                   |
| **\#**   | 3 vertical bridges                   |
| **a**    | island requiring 10 adjacent bridges |
| **b**    | island requiring 11 adjacent bridges |
| **c**    | island requiring 12 adjacent bridges |

<img width="285" alt="Screen Shot 2024-03-15 at 12 52 46" src="https://github.com/aidantze/projects.github.io/assets/122945487/8b12ee28-64b5-45f2-a36e-9d847cbd1b9b">

*img: model-based agent successfully playing Hashiwokakero in a terminal environment*

[Back to Top](#projects.github.io)

---

## Database Systems and Computer Networks

### comp3331
Computer Networks and Applications

> Feb - Apr 2025

This networks assignment involved the creation of **_SockForums_ 🧦**, an online forum application that operates in the terminal environment and communicates between client and server using UDP and TCP protocols.

Users register/login with a username and password stored in a credentials.txt file in the server (yes, this isn't very secure, but it had to be implemented according to assignment specification). Threads are created and stored in individual files in the server containing messages and file upload notifications. Users can create, list and delete threads, and create, read, edit and delete messages, plus they can request to upload a file to a thread or download a file from a thread. Finally, the user can logout safely. 

UDP was used for all command interactions, while TCP was reserved specifically for file transfers. Multi-threading was implemented to handle concurrency, so the server can handle two users logging in with the same username simultaneously. Error messages are communicated from server and client to prompt retransmission in the event of packet loss. 

<img width="1079" alt="Screenshot 2025-04-30 at 15 12 52" src="https://github.com/user-attachments/assets/2dbf052a-288b-4138-8a13-50dcc8731c3f" />

*img: screenshot of terminal with 1 server and 2 clients over UDP connection, clients simultaneously login with same username, only 1 is accepted*


### fins3646
Toolkit for Finance

> Feb - Apr 2024

#### project2 - Event Study

> [!NOTE]
> This project is a group collaboration!

A project that performed some introductory data manipulation using pandas, before using the data to analyse whether total volatility has any effect on a long-short portfolio consisting of top-performing NYSE stocks. The event study was deliberately made unclear for us to figure out the null hypothesis for ourselves. 


### comp3311
Database Systems

> Feb - Apr 2023

#### ass2 - Pokemon Database
An assignment which uses both Python and SQL to store pokemon data, and uses this data to calculate attack values in a simulated pokemon duel.

#### ass1 - Beer Database
An assignment which uses SQL to store and manage data about different kinds of beer produced in/imported to Australia. The focus of this assignment was on basic database techniques including merging tables. 

[Back to Top](#projects.github.io)

---

## Advanced Programming and Design

### comp6080
Web Frontend Programming

> Feb - Apr 2026

This course taught some fundamentals of web programming and UX design, usability, accessibility, testing and deployment. It progressed through fundamentals of web programming (HTML, CSS, Node.js) before moving into React + Vite architecutres, routing, component rendering and tailwind.css in-class styling. 

<details>
  <summary><mark>Keywords</mark></summary>
  HTML5, Semantic HTML, CSS3, Flexbox, CSS Grid, Responsive Web Design, JavaScript, eslint, Document Object Model, DOM Manipulation, Event Handling, Asynchronous Programming, Promises, Async/Await, Fetch API, React.js, JSX, React Hooks, useState, useEffect, useContext, useMemo, useCallback, useRef, Custom Hooks, State Management, Context API, React Router, Client-Side Routing, Virtual DOM, Component-Based Architecture, Functional Components, Props, Tailwind CSS, Styled Components, CSS Modules, Mobile-First Design, Media Queries, Dynamic Styling, Component Testing, End-to-End Testing, Cypress, Mocking, Test-Driven Development, Deployment, Vercel, Version Control, Git, GitHub, GitLab, Webpack, Vite, Package Managers, NPM, Web Vitals, Browser Compatibility, Responsiveness, Tablet Design, Desktop Design, Mobile Design, CORS, LocalStorage, Polling, Code Reviews, Pair Programming, UX Design, Figma, Prototyping, User Flows, Information Architecture, Visual Hierarchy, Typography, Color Theory, Font Design, Interaction Design, Web Accessibility, A11y, WCAG 2.1 Compliance, ARIA Roles, Semantic Landmarks, Keyboard Navigation, Screen Reader Optimization, Focus Management, Color Contrast, Alt Text
</details>

#### presto — Slide Maker application

> [!NOTE]
> This project is a pair collaboration!

This pair project involved the creation of **_presto_**, a web application similar to [slides.com](slides.com) for creation and previewing of slides and presentations. Users can create and login to their accounts, create slides, add text, image, video and code elements to the slide, move, resize, delete or edit these elemnts' properties (font, colour, image URL, etc.), and change slide background colour. Users can also edit the title and thumbnail of their presentations. Most impressively, each slide can also have a transition into it, and there's a whole revision history section to allow users to revert to a previous version of the presentation. Finally a preview button allows them to present in fullscreen.

My contribution to the project was pretty much all slide page functionality, and initial routing setup, on top of overall styling with UX, usability and accessibility considerations in mind. I added page persistence via local storage management, and  modules and interfaces for typescript type safety. I also deployed the frontend to Vercel. The biggest challenge to the project was in the move/resize functionality, which kept breaking whenever a new feature was added (e.g. editing text). Meanwhile my parter worked on the login/register auth functionality, querying to the backend and deploying the backend whilst also doing preview and transitions.

The requirements were strict in some layout components, but freedom was given for pretty much everything else. A separate report was also written documenting an alternative end-to-end testing route, and justifications for this route. 

**Links:**
- [GitHub repo](https://github.com/aidantze/presto-deploy3) (link may not work for a private repo)
- [Deployed frontend](https://z5360925-presto-deploy.vercel.app/)

<img width="1347" height="829" alt="presto-home" src="https://github.com/user-attachments/assets/f590fb09-4193-47b1-9d1a-29b625808e01" />

*img: screenshot of the home page for the presto application*

<img width="1426" height="924" alt="presto-slide" src="https://github.com/user-attachments/assets/063d898d-f6d8-455d-9087-4b97161d8248" />

*img: screenshot of the slides page for the presto application*

#### qanda – Q&A forum application

This assignment involved the creation of **_qanda_**, a tech-themed Q&A forum application. Users can create accounts, forum threads and messages within threads. Messages are nested based on replies to other messages. They can view theirs and others' profiles and admin privileges if they are an admin.

The challege here was to go back to fundamentals of web frontend programming and only use HTML, CSS and Node.js, with only some styling libraries like tailwind allowed. This means for such a single page application, the routing and state management had to be done manually. On top of this, a few challenging components in the specification were completed: Polling and infinite scroll allow threads and messages to be loaded progressively and updated live without requiring a refresh, while static feed offline access allows the most recent thread to be cached and retrieved when internet is down.

The requirements were very strict in terms of layout, positioning and id names of elements, but freedom was given for overall UI/UX styling and other usability decisions. 

<img width="1464" height="928" alt="qanda-dashboard" src="https://github.com/user-attachments/assets/fa116fc3-cb5b-426f-ad87-5e2fc0fe4a80" />

*img: screenshot of the dashboard page for the qanda application*

<img width="1464" height="928" alt="qanda-thread" src="https://github.com/user-attachments/assets/d48b9dfa-971f-4a96-889e-9aec7db1b25c" />

*img: screenshot of the thread page for the qanda application*

#### 2048 (tutorial exercise 8e)

This was a tutorial exercise where we would get familiar with Node.js and React.js by making a simple game of 2048. The focus here was on useState, useEffect and useCallback, and being able to build a simple web game in a short space of time in preparation for the final exam.

<img width="668" height="716" alt="2048-fail" src="https://github.com/user-attachments/assets/283c3562-66fc-44fd-a448-3a1aff538d10" />

*img: screenshot of the main page for the 2048 application*


### comp6991
Solving Modern Programming Problems with Rust

> Jun - Aug 2026

This course taught advanced Rust principles like ownership and borrowing, modularity, traits/generics, macros, closures, lifetimes, concurrency and unsafe Rust. 

<details>
  <summary><mark>Keywords</mark></summary>
  Rust Programming Language, Systems Programming, Memory Safety, Ownership, Borrowing, Borrow Checker, Move Semantics, Copy vs Clone, Resource Acquisition Is Initialization, RAII, Smart Pointers, Box, Rc, Arc, RefCell, Cell, Modularity, Modules, Crate, Cargo, Workspace, Visibility, Public vs Private, Trait System, Traits, Associated Types, Supertraits, Monomorphization, Generics, Generic Constraints, Dynamic Dispatch, Trait Objects, vtable, Declarative Macros, macro_rules!, Procedural Macros, Derive Macros, Attribute Macros, Function-like Macros, TokenStream, Syn, Quote, Closures, Fn, FnMut, FnOnce, Higher-Rank Trait Bounds, HRTB, Environments and Capturing, Lifetimes, Lifetime Annotations, Lifetime Elision, Static Lifetime, Anonymous Lifetimes, Covariance, Contravariance, Invariance, Concurrency, Multithreading, Threads, Mutex, RwLock, Channels, mpsc, Message Passing, Shared State Concurrency, Send and Sync Traits, Atomics, Memory Barriers, Async/Await, Futures, Tokio, Executor, Unsafe Rust, Unsafe Blocks, Dereferencing Raw Pointers, NonNull, FFI, Foreign Function Interface, Undefined Behavior, UB, Pinning, PhantomData, Memory Layout, Data Alignment, Type System, Zero-Cost Abstractions.
</details>

#### plaza - Reddit r/place using Rust Concurrency

An assignment to implement the Reddit April Fools social event known as "r/place" but in a terminal environment. Users place a pixel on a large grid but have to wait some time before placing another one. The service had to allow multiple users to use the system, handling simultaneous actions and slow connections. The focus of this assignment was on Rust concurrency (scope threading, arc/mutex and send/sync trait channels), traits/generics, closures and macros without using any form of unsafe Rust.

#### ortalab - Balatro card/deck scorer system

An assignment to implement a Balatro scoring backend. Cards and jokers are added to the system and the system calculates the total score of the cards with the effects of Balatro jokers applied. As part of a bonus feature, I build a basic frontend and connected that to this backend to demonstrate API development in Rust and integration for Fullstack applications (which also required some threading). The focus of this assignment was on Rust ownership rules, lifetimes, modularity and testing. 

<img width="1463" height="846" alt="Screenshot 2026-07-13 at 20 20 15" src="https://github.com/user-attachments/assets/97fdd430-6f52-474f-baca-34647641f08a" />

*img: screenshot of the main page for the Balatro scorer frontend*


### comp6771
Advanced C++

> Jun - Aug 2025

This course taught advanced c++ practices like operator overloading, iterators, dynamic polymorphism, memory management, templates and metaprogramming.

<details>
  <summary><mark>Keywords</mark></summary>
  C++ Language, C++, Systems Programming, Operator Overloading, Binary Operators, Unary Operators, Copy Assignment Operator, Move Assignment Operator, Subscript Operator, Function Call Operator, Spaceship Operator, Three-Way Comparison, Friendship and Operators, Standard Template Library, STL, Iterators, Input Iterators, Output Iterators, Forward Iterators, Bidirectional Iterators, Random Access Iterators, Contiguous Iterators, Custom Iterators, Iterator Categories, std::iterator_traits, Ranges, std::ranges, Sentinels, Dynamic Polymorphism, Inheritance, Virtual Functions, Pure Virtual Functions, Abstract Base Classes, Virtual Method Table, vtable, Virtual Pointer, vptr, Dynamic Casting, dynamic_cast, RTTI, Runtime Type Information, Object-Oriented Programming, OOP, Override Specifier, Final Specifier, Object Layout, Memory Management, Resource Acquisition Is Initialization, RAII, Stack Allocation, Heap Allocation, Dynamic Memory, Raw Pointers, Smart Pointers, std::unique_ptr, std::shared_ptr, std::weak_ptr, Custom Deleters, Placement New, Custom Memory Allocators, Memory Leaks, Dangling Pointers, Double Free, AddressSanitizer, ASan, Move Semantics, Rvalue References, std::move, std::forward, Perfect Forwarding, Rule of Three, Rule of Five, Rule of Zero, Templates, Function Templates, Class Templates, Variable Templates, Template Specialization, Partial Specialization, Template Argument Deduction, Concepts and Constraints, std::enable_if, SFINAE, Substitution Failure Is Not An Error, Template Metaprogramming, TMP, Compile-Time Evaluation, constexpr, consteval, constinit, Type Traits, std::is_same, Variadic Templates, Parameter Packs, Fold Expressions, Expression Templates, Policy-Based Design, Curiously Recurring Template Pattern, CRTP, Static Polymorphism, Zero-Overhead Abstractions.
</details>

#### ass3 - General Directed Weighted Graph

An assignment to implement a directed weighted graph templated class from scratch. This class allows for the construction and management of graphs, graph nodes and edges, and edges can be weighted or unweighted whilst inheriting virtual methods from its parent class. The graph also includes a graph iterator class to iterate over the edges in the graph, in the order in which edges are added (rather than using Dijkstra's algorithm or other graph traversal method). A lot of unit tests were also expected to be written to test the behaviour of this class.

This assignment focuses on the use of smart pointers, dynamic polymorphism and templates to save on memory, for dynamic, generic programming.

#### ass2 - Filtered String View

An assignment to implement a filtered string view class from scratch. This class allows for the construction and management of a string view that also stores a predicate for filtering the inner string. The view also includes an iterator class to iterate over the characters in the filtered string. A lot of unit tests were also expected to be written to test the behaviour of this class.

This assignment focuses on the use of exception handling, operator overloading and iterator management for static yet robust programming.


### seng2011
Formal Verification workshop

> Sept - Nov 2022

This course was a formal verification course, which used mathematical predicates and Dafny to prove the validity of all internal statements within an algorithm or function (white-box testing). 

One of the assignments involved applying the Dutch Flag Sort algorithm to efficiently sorting a sample of DNA, of which there would be billions and billions of DNA-pairs, and 4 different permuations of these pairs to sort through. In terms of Big-O notation for time complexity, the Dutch Flag Sort algorithm reduces an O(n^2) sorting algorithm to an O(n) sorting algorithm (hence why it's my favourite sorting algorithm!).

<img width="595" alt="Screen Shot 2024-06-01 at 21 14 14" src="https://github.com/aidantze/projects.github.io/assets/122945487/c44486d9-0ff9-460d-bd4c-8bc3f4971cf0">

*img: code screenshot of formal verification for DNA sorting algorithm*


### comp2511
Object-Oriented Design and Programming

> Sept - Nov 2023

#### assignment-ii - Dungeon-crawler game

> [!NOTE]
> This project is a pair collaboration!

Improves upon the current dungeon-crawler game by implementing new features. My partner worked on a logic gates feature. Meanwhile I worked on the snakes feature, which is a new enemy with complex behaviour, and evolution of requirements, which involved creating goals for takedown of enemies. In addition I did the majority of the open refactoring section, and contributed to both individual and pair blogging. The focus of this assignment was on design patterns and refactoring in Java. 

<img width="819" alt="Screen Shot 2024-06-01 at 20 58 04" src="https://github.com/aidantze/projects.github.io/assets/122945487/755d18d7-edf4-422e-bf51-a44ef8031c73">

*img: pair blog documenting changes I made while implementing the Snakes feature*

#### assignment-i - Satellite Simulation
Simulates the orbit of satellites around Jupiter using basic object-oriented programming techniques in Java. The focus of this assignment was on streams and debugging in Java. 


### comp2521
Data Structures and Algorithms

> Sept - Nov 2022

#### ass2 - Pagerank
An assignment which uses graph algorithms such as Dijkstra path find, and advanced mathematical formulas, to calculate the pagerank value for web pages, to assist in recommendation of pages to a user in a search engine. 

#### lab07 - Maze Simulation
A lab exercise which tests the effectiveness of Depth First Search and Breadth First Search in solving a maze.

#### ass1 - Flight Database
An assignment which uses a tree data structure to perform operations in managing a basic flight database.

[Back to Top](#projects.github.io)

