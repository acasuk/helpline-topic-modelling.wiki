# Topic modelling

- GSDMM + Word2Vec modelling (Phil's method)
    - Generate GSDMM models per call
    - Calculate 'average' keyword embedding per topic per call: centroid of set of vectors weighted by occurrence of keyword
    - Cluster analysis of topic embeddings
    - Establish what the topics are
        - Calculate 'average' embedding per cluster (centroid of vectors in cluster) and see what the closest word is
        - Alternatively, use an LLM to interpret closest word to each vector alongside call texts for context
- Top2Vec modelling
    - Do Top2Vec
    - Interpret topics
    - Reinterpret topics using an LLM and compare
- BERTopic modelling
    - Acquire more compute resource
    - Do BERTopic (or compare to Bright's results)
    - Interpret topics
    - Reinterpret topics using an LLM and compare
- Compare topic models
- Choose a model
- Build ML model to auto classify incoming transcripts into topics

# Analysis

- Chart topic trends over time
    - Trends per month
    - More granular if we can link back to DCS metadata and get timestamps
    - Trends within each call (chart which topic per sentence using GSDMM results)
- Acquire DCS call metadata
- Chart DCS categories/subcategories trends over time
- Compare topic model trends to DCS trends
- Write report

# Dashboard

- Share generated topics with Helpline team, establish which they would like to track
- Build ML model to auto detect Helpline's chosen topics
- Build dashboard to track Helpline's chosen topics