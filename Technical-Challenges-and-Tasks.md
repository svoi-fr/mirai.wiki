Current document outlines the technical challenges, issues to be resolved, and features to be implemented.

#### 1. Knowledge Base Management with Vespa AI
[Vespa AI](https://docs.vespa.ai/) is used for data storage and indexing. When there is a request, there is a yql query going into the database, retrieving the document chunks. Each chunk is identified by two embedding vectors: one for page title, another for text within the chunk. These are generated using [intfloat/multilingual-e5-base](https://huggingface.co/intfloat/multilingual-e5-base) model. Keyword search is performed as well. Current database schema and current ranking formula are defined in [danswer_chunk.sd](https://github.com/svoi-fr/mirai/blob/main/backend/danswer/document_index/vespa/app_config/schemas/danswer_chunk.sd). The driver is found in [index.py](https://github.com/svoi-fr/mirai/blob/main/backend/danswer/document_index/vespa/index.py) 

- **Challenge**: Enhancing search capabilities to include various metadata such as conversation topics, user location, legal status, etc.
  - **Related Backlog User Stories**: 
    - User Story 1: Conversational Capability and Accurate Answers
    - User Story 9: Knowledge Base Structure
    - User Story 10: Knowledge Base Content
  - **System Requirements**:
    - Accurate information retrieval
  - **Issues and Tasks**:
    - **Automatic Metadata Tagging**:
      - **Issue**: Current search only by embedding proximity and keywords.
      - **Task**: Develop a tagging algorithm to automatically tag documents with relevant metadata.
    - **Improved Query Prompts**:
      - **Issue**: Need optimized prompts for search results.
      - **Task**: Create and test prompts that utilize the newly tagged metadata.

#### 2. Large Language Model (LLM) Adaptation
The LLM we're going with at this moment is [Mistral AI](https://docs.mistral.ai/). It has a range of nice, lightweight, and open-source models. The models can be fine-tuned. Their API is cheap, fast, and their privacy policy is good. That said, the base Danswer stack is tuned to ChatGPT. As such, some modifications have to be made to it's [LLM flows](https://github.com/svoi-fr/mirai/tree/main/backend/danswer/llm) and [prompts](https://github.com/svoi-fr/mirai/tree/main/backend/danswer/prompts). Furthermore, new prompts and llm actions have to be added to accommodate changes done to the Vespa [indexing system](https://github.com/svoi-fr/mirai/wiki/Technical-Challenges-and-Tasks#1-knowledge-base-management-with-vespa-ai).

- **Challenge**: Adapting current prompts and implementing new LLM flows for better querying of Vespa using NED values and metatags.
  - **Related Backlog User Stories**:
    - User Story 1: Conversational Capability and Accurate Answers
    - User Story 2: Context-Aware Conversation
    - User Story 7: User Profiling for Contextual Responses
    - User Story 8: User Feedback
  - **System Requirements**:
    - Personalized user experience
    - Status-based information
    - Enhanced language model performance
    - Accurate and relevant responses
  - **Issues and Tasks**:
    - **Prompt Adaptation**:
      - **Issue**: Current prompts are written for ChatGPT but using Mistral AI.
      - **Task**: Adapt existing prompts to be compatible with Mistral AI and implement new LLM flows for enhanced querying.  
    - **Define and Implement User Flows**:
      - **Issue**: Different needs for procedures, locations, organizations, jobs, housing, etc.
      - **Task**: Develop specific interaction flows for various needs and ensure these flows are intuitive.
    - **User Status Integration**:
      - **Issue**: Need tailored information based on user status.
      - **Task**: Query users about their status, tailor responses based on status, and develop algorithms to prioritize relevant information.
    - **Custom Model Fine-Tuning**:
      - **Issue**: Need for improved querying.
      - **Task**: Consider fine-tuning a custom Mistral model to better match project requirements.
    - **Self-Hosting LLM**:
      - **Issue**: Sending data to external LLM services.
      - **Task**: Set up self-hosting for the LLM to keep data processing entirely within the system and avoid external data transfer.


#### 3. Data Relevancy and User Location Identification
Current system works very well in retrieving relevant information regarding general issues. But it does not take into account the specifics of user situation. And it needs improvement on it's [results ranking](https://github.com/svoi-fr/mirai/wiki/Technical-Challenges-and-Tasks#1-knowledge-base-management-with-vespa-ai).

One of the issues - is that it does not take into account recency of information. A lot of data being parsed is outdated. The algorithm includes sorting by date - but only the retrieval date, not when the document had been published. Some techniques have to be implemented to date the documents correctly. Relevant meta-data should be identified from the documents and used in ranking as well.

- **Challenge**: Ensuring that search results are relevant and up-to-date, and tailoring results based on user location.
  - **Related Backlog User Stories**:
    - User Story 1: Conversational Capability and Accurate Answers
    - User Story 2: Context-Aware Conversation
    - User Story 3: Deployment on Instant Messaging Platforms
    - User Story 7: User Profiling for Contextual Responses
  - **System Requirements**:
    - Relevant and recent information retrieval
    - Location-based services
  - **Issues and Tasks**:
    - **Relevancy Algorithms**:
      - **Issue**: Outdated information in search results.
      - **Task**: Implement metadata tagging for document dates, enhance search algorithms to weigh recency, and include date range filters.
    - **Location-Based Relevancy**:
      - **Issue**: Need to identify user location and prioritize local resources.
      - **Task**: Develop a system to query the user’s location, integrate location data into search algorithms, and create algorithms to differentiate location-sensitive and country-wide information.

#### 4. Multi-Language Detection and Prioritization
Indexed docs are available in different languages. Embedding model and the [LLM](https://github.com/svoi-fr/mirai/wiki/Technical-Challenges-and-Tasks#2-large-language-model-llm-adaptation) can handle it. But still, the system requires ensuring that it functions correctly - providing replies, and prioritizing references in language that the user can understand.

- **Challenge**: Implementing language detection in conversation treatment and document retrieval flows, prioritizing documents in the user's language.
  - **Related Backlog User Stories**:
    - User Story 1: Conversational Capability and Accurate Answers
    - User Story 2: Context-Aware Conversation
  - **System Requirements**:
    - Multi-language support
    - Language-based prioritization
  - **Issues and Tasks**:
    - **Language Detection in Conversations**:
      - **Issue**: Need to detect and handle multiple languages in conversations.
      - **Task**: Implement language detection algorithms in the conversation treatment flow to handle user input in various languages.
    - **Language-Based Document Prioritization**:
      - **Issue**: Prioritizing documents based on the user's language.
      - **Task**: Modify the document retrieval flow to prioritize documents available in the user's language.

#### 5. Web Scraping and Data Organization
Current web crawler connector has a number of issues. First of all, there is no boilerplate code removal. So it gets indexed along with everything else - both putting extra workload on the system, and reducing efficiency of document retrieval. There is no scraper caching mechanishm implemented. Caching needs to be implemented - so that it doesn't crawl thousands of pages every time it's launched, which could lead in blocks. And so that updated meta extraction / classification can be executed on all documents in the database without re-launching the scraper, or re-calculating the embeddings unless neccesary. Scraper [front end](https://github.com/svoi-fr/mirai/wiki/Technical-Challenges-and-Tasks#8-web-frontend-implementation) should be update as well. [UseScraper](https://usescraper.com/) web-scraper service shows a good example for a webscraper interface that's complete with boilerplate removal, document overview, and different modes of data acquisition - crawling/scraping.

- **Challenge**: Sorting out boilerplate text, identifying metatags, and organizing data effectively.
  - **Related Backlog User Stories**:
    - User Story 2: Context-Aware Conversation
    - User Story 9: Knowledge Base Structure
    - User Story 10: Knowledge Base Content
    - User Story 11: Knowledge Base Updates by Group Moderators
  - **System Requirements**:
    - Accurate and relevant data extraction
    - Real-time data updates
  - **Issues and Tasks**:
    - **Enhanced Scraper/Crawler**:
      - **Issue**: Extraction of boilerplate text and lack of document organization.
      - **Task**: Improve the scraper to filter out boilerplate text and implement real-time identification and extraction of metatags, dates, and locations.
    - **Document Organization System**:
      - **Issue**: Lack of document organization and metadata view.
      - **Task**: Develop a system to catalog documents based on type, with metadata such as contact details and opening hours. Create an admin panel to view, tag, and organize documents.

#### 6. Deployment and Overall Architecture
In it's testing configuration, the system runs on a moderately powerful VPS. Indexer is a [heavy consumer](https://github.com/svoi-fr/mirai/wiki/Technical-Challenges-and-Tasks#1-knowledge-base-management-with-vespa-ai) - embeddings have to be generated constantly. Docker compositor setup could be modified to run the components independently. Danswer already supports [kubertenes](https://docs.danswer.dev/resourcing) deployment, another possible solution could be hosting the embedder on a different service.

- **Challenge**: Optimizing the deployment architecture and resource allocation to reduce latency and improve performance.
  - **Related Backlog User Stories**:
    - User Story 2: Context-Aware Conversation
    - User Story 9: Knowledge Base Structure
  - **System Requirements**:
    - Efficient resource utilization
    - Reliable system performance
  - **Issues and Tasks**:
    - **Resource Optimization**:
      - **Issue**: Single VPS for scraping and message treatment, leading to high latency (2 minutes for complete responses). Decentralizing scraping can significantly reduce response times.
      - **Task**: Distribute scraping tasks to separate servers, implement separate development and production environments to reduce latency to under 20 seconds. Explore the most cost-effective solutions to achieve this.
    - **Hosting Considerations**:
      - **Issue**: Potential need for external hosting.
      - **Task**: Explore options for hosting the embedder model and potentially the LLM separately, ensuring cost-effective solutions while maintaining optimal performance.

#### 7. Integration of Telegram Data
Our colleagues at [AskRobot](https://move.askrobot.io/) offered to assist with implementing Telegram group search. The system works quite well in group search. But since the bot is to be deployed on public channels, some additional data processing needs to be implemented to [analyse the messages](https://github.com/svoi-fr/mirai/wiki/Technical-Challenges-and-Tasks#2-large-language-model-llm-adaptation) on-line, without compromising computational capacity of the system.

- **Challenge**: Analyzing and integrating data from Telegram public groups while ensuring privacy.
  - **Related Backlog User Stories**:
    - User Story 4: Group Chat Integration
    - User Story 5: Temporary Session/Conversation Content
    - User Story 6: Privacy Compliance
    - User Story 11: Knowledge Base Updates by Group Moderators
  - **System Requirements**:
    - Integration with external data sources
    - Real-time data analysis
    - Privacy compliance
  - **Issues and Tasks**:
    - **Data Integration**:
      - **Issue**: Need to detect metadata from Telegram discussions.
      - **Task**: Establish a pipeline for integrating Telegram data and develop algorithms to extract and tag metadata.
    - **Bot Flows for Group Use**:
      - **Issue**: Admin interaction and spam/misinformation detection.
      - **Task**: Define and implement different flows for admins to mark valuable info, spam, or misinformation, and automate the detection and treatment of marked data.
    - **No Data Caching**:
      - **Issue**: Current system caches conversation data in the database.
      - **Task**: Modify the system to avoid storing any conversation data, ensuring all data remains ephemeral and is not saved beyond the session.
    - **Auto-Answer and Contact Line Integration**:
      - **Issue**: Group admins need to specify questions for auto-answers and filter trivial requests.
      - **Task**: Allow group admins to specify questions for automatic answers and implement a flow to use the bot as a front for contact lines, escalating to live operators for urgent issues like abuse or legal assistance.

#### 8. Web Frontend Implementation
The system includes a back office web front for managing the [connectors](https://github.com/svoi-fr/mirai/wiki/Technical-Challenges-and-Tasks#5-web-scraping-and-data-organization), and various system settings. Newly added modules should have their own settings panels. Instruments should be added to sort through the data, display it, and modify the meta. There is currently no way to view Vespa chunk contents or to organize or edit meta-tags, or to assure they're attributed correctly. This functionality is essential as new database features are implemented.

- **Challenge**: Providing a searchable interface for collected guides on websites and an admin back office.
  - **Related Backlog User Stories**:
    - User Story 3: Deployment on Instant Messaging Platforms
    - User Story 7: User Profiling for Contextual Responses
    - User Story 8: User Feedback
    - User Story 12: NGO Integration
  - **System Requirements**:
    - User-friendly interface for both users and administrators
    - Searchable content
  - **Issues and Tasks**:
    - **Frontend Development for User Interface**:
      - **Issue**: Need to develop a web front that integrates with the backend search capabilities.
      - **Task**: Design and develop a web interface for searching and accessing guides, ensuring it is user-friendly and accessible.
    - **Admin Back Office Development**:
      - **Issue**: Need for a robust admin interface to manage data and chatbot interactions.
      - **Task**: Develop an admin back office interface for system administrators and group chat moderators to manage documents, view and tag resources, and monitor chatbot interactions.

#### 9. Automated Content Generation for Promotion
The system could provide well-sourced articles on a variety of topics. This could be used for promotion, demonstrating the capabilites, and can by implemented by setting up an automated Telegram channel. This is also an opportunity to produce targeted content covering rarely covered topics.

- **Challenge**: Generating and promoting content to raise awareness about human rights and the chatbot's capabilities.
  - **Related Backlog User Stories**:
    - User Story 12: NGO Integration
  - **System Requirements**:
    - Content generation and scheduling
    - Promotion and outreach
  - **Issues and Tasks**:
    - **Theme Identification and Prompt Generation**:
      - **Issue**: Need to identify relevant themes and generate engaging prompts for content.
      - **Task**: Research and identify themes for human rights-related articles. Create prompts to generate interesting and informative content.
    - **Automated Content Posting**:
      - **Issue**: Regularly generating and posting content to promote the chatbot.
      - **Task**: Set up an automated Telegram channel to post generated articles. Schedule regular content updates and ensure the articles are engaging and informative.

#### 10. Financial Sustainability
Gotto get some cash to keep the servers running, pay for tokens. Ideally, sustainable funding should be secured to keep it running for a period even after the system is delivered. Some development work will need to be outsourced - which should be budgeted for as well.
- **Challenge**: Securing funding and managing expenses.
  - **Related Backlog User Stories**:
    - User Story 12: NGO Integration
  - **System Requirements**:
    - Sustainable funding model
  - **Issues and Tasks**:
    - **Funding Strategy**:
      - **Issue**: Current minimal expenses but need for sustainable funding.
      - **Task**: Identify operational expenses, make projections, factor in scaling
      - **Task**: Identify potential grants and sponsors, develop a financial plan to ensure long-term sustainability.