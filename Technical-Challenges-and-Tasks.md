Current document outlines the technical challenges, issues to be resolved, and features to be implemented.

#### 1. Knowledge Base Management with Vespa AI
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
- **Challenge**: Adapting current prompts and implementing new LLM flows for better querying of Vespa using NED values and metatags.
  - **Related Backlog User Stories**:
    - User Story 1: Conversational Capability and Accurate Answers
    - User Story 2: Context-Aware Conversation
    - User Story 8: User Feedback
  - **System Requirements**:
    - Enhanced language model performance
    - Accurate and relevant responses
  - **Issues and Tasks**:
    - **Prompt Adaptation**:
      - **Issue**: Current prompts are written for ChatGPT but using Mistral AI.
      - **Task**: Adapt existing prompts to be compatible with Mistral AI and implement new LLM flows for enhanced querying.
    - **Custom Model Fine-Tuning**:
      - **Issue**: Need for improved querying.
      - **Task**: Consider fine-tuning a custom Mistral model to better match project requirements.
    - **Self-Hosting LLM**:
      - **Issue**: Sending data to external LLM services.
      - **Task**: Set up self-hosting for the LLM to keep data processing entirely within the system and avoid external data transfer.

#### 3. Data Relevancy and User Location Identification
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

#### 7. User-Specific Flows and Status-Based Customization
- **Challenge**: Creating different user flows based on user needs and statuses.
  - **Related Backlog User Stories**:
    - User Story 1: Conversational Capability and Accurate Answers
    - User Story 2: Context-Aware Conversation
    - User Story 5: Temporary Session/Conversation Content
    - User Story 7: User Profiling for Contextual Responses
  - **System Requirements**:
    - Personalized user experience
    - Status-based information
  - **Issues and Tasks**:
    - **Define and Implement User Flows**:
      - **Issue**: Different needs for procedures, locations, organizations, jobs, housing, etc.
      - **Task**: Develop specific interaction flows for various needs and ensure these flows are intuitive.
    - **User Status Integration**:
      - **Issue**: Need tailored information based on user status.
      - **Task**: Query users about their status, tailor responses based on status, and develop algorithms to prioritize relevant information.

#### 8. Integration of Telegram Data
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

#### 9. Web Frontend Implementation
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

#### 10. Automated Content Generation for Promotion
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

#### 11. Financial Sustainability
- **Challenge**: Securing funding and managing expenses.
  - **Related Backlog User Stories**:
    - User Story 12: NGO Integration
  - **System Requirements**:
    - Sustainable funding model
  - **Issues and Tasks**:
    - **Funding Strategy**:
      - **Issue**: Current minimal expenses but need for sustainable funding.
      - **Task**: Identify potential grants and sponsors, develop a financial plan to ensure long-term sustainability.