Overview of Datasets:

The datasets used for this analysis are being kept confidential, along with player names, social media handles, and identifying statistics, in order to respect the privacy of the parties involved.

The first dataset covers 9,590 data points draw from :

Instagram comment - 3,190 player-relevant comments 
Reddit threads - 2,376 player-relevant comments
X threads - 3,118 player-relevant comments 
Professional news articles - 906 text units from 50 unique full-text articles

The dataset covers articles and social media discussions from February 2025 to November 2026. 

The second dataset covers 2,145 data points drawn from:

Instagram comments - 456 player-relevant comments 
Reddit threads - 345 player-relevant comments 
YouTube comments - 675 player-relevant comments 
X threads - 417 player-relevant comments 
News articles - 252 text units from 20 unique full-text article

The dataset covers articles and social media discussions from February 2025 to November 2026.

Each data point in both datasets was labelled for sentiment toward Player A (positive, neutral, negative or mixed); see Data & Method Notes for how these labels were produced and cross-checked.


Data & Method Notes:

Primary labels - Every fan comment and article sentence was labelled for sentiment toward Player A using AI-assigned labels that are specific to the player discussed. 

NLP & Transformers - Compared two sentiment approaches: VADER with a custom football lexicon, and a pretrained RoBERTa-based transformer. 

Topic Modelling - Used BERTopic on fan comments to discover recurring themes, then built a keyword codebook from those findings to assign topics consistently across fan comments and articles.

Lift Analysis - Applied lift to see which topics split opinion rather than just attract discussion, identifying the overrepresented and underrepresented sentiments for each topic.

Comparative Analysis - Compared professional coverage against fan comments by topic, using net sentiment score (% positive minus % negative). Also compared sentiment toward the player with sentiment toward a teammate who was discussed in the same threads, and tracked sentiment over time.

Limitations - Convenience sample from Player A-centred threads and articles: only the comments captured in the source files are included, so results are not representative of all fans. Social media datasets contain multiple comments from single reply feeds from multiple posts.
