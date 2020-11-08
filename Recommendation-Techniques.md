# 1. Phases

1. Information collection 
* Explicit feedback: The system normally prompts the user through the system interface to provide ratings for items in order to construct and improve his model
* Implicit feedback: The system automatically infers the user’s preferences by mon- itoring the different actions of users such as the history of pur- chases, navigation history, and time spent on some web pages, links followed by the user, content of e-mail and button clicks among others.
+ Hybrid feedback: This can be achieved by using an implicit data as a check on explicit rating or allowing user to give explicit feedback only when he chooses to express explicit interest
2. Learning
It applies a learning algorithm to filter and exploit the user’s features from the feedback gathered in information collection phase.
3. Recommendation
![image](https://user-images.githubusercontent.com/33202527/98470346-4f80ca80-21e5-11eb-9113-93babd9c5f6c.png)
The system recommends or predicts what kind of items the user may prefer. This can be made either directly based on the dataset collected in information collection phase which could be mem- ory based or model based or through the system’s observed activities of the user

Reference: Recommendation systems - Principles, methods and evaluation (Isinkaye, Folajimi, Ojokoh - 2015)

# 2. Recommendation Techniques
1. Content-based filtering
2. Collaborative filtering
* Memory based techniques
* Model-based techniques
3. Hybird filtering
* Weighted hybridization
* Switching hybridization
* Cascade hybridization
* Mixed hybridization
* Feature combination
* Feature augmentation

# 3. Evaluation metrics for recommendation systems
1. Collaborative Filtering:
Andere mochten auch diese Filme
unabhängig von der Kategorie
This method makes automatic predictions (filtering) about the interests of a user by collecting preferences or taste information from many users (collaborating). The underlying assumption of the collaborative filtering approach is that if a person A has the same opinion as a person B on a set of items, A is more likely to have B's opinion for a given item than that of a randomly chosen person.
2. Content-Based Filtering
Basierend auf den Filmen die du geschaut hast, empfehlen wir
Sehr Kategorieabhängig
This method uses only information about the description and attributes of the items users has previously consumed to model user's preferences. In other words, these algorithms try to recommend items that are similar to those that a user liked in the past (or is examining in the present). In particular, various candidate items are compared with items previously rated by the user and the best-matching items are recommended.
3. Hybrid methods:
Recent research has demonstrated that a hybrid approach, combining collaborative filtering and content-based filtering could be more effective than pure approaches in some cases. These methods can also be used to overcome some of the common problems in recommender systems such as cold start and the sparsity problem.