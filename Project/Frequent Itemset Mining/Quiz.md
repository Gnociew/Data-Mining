# Quiz: Frequent itemset mining

<center> 数据科学与工程学院&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;刘蔚璁&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10225501443 </center>

### 1. Consider the market basket transactions shown in Table 5.2.

![image-20250421172821557](/Users/gnociew/Library/Application Support/typora-user-images/image-20250421172821557.png)

#### **(a) What is the maximum number of association rules that can be extracted from this data (including rules that have zero support)?**

The total number of distinct items in the transactions is $6$: {Milk, Beer, Diapers, Bread, Butter, Cookies}. Therefore, the total number of possible association rules is given by:
$$
\begin{align}
R &= \sum_{k=1}^{6-1} \left[ \binom{6}{k} \times \sum_{j=1}^{6-k} \binom{6-k}{j} \right]\\
&= 3^6 - 2^7 +1\\
&= 602
\end{align}
$$
  Thus, the total number of possible association rules is $602$.

#### **(b) What is the maximum size of frequent itemsets that can be extracted (assuming minsup > 0)?**

Frequent itemsets are those that exceed the minimum support threshold. Assuming $\text{minsup}>0$, the largest frequent itemset would contain as many items as possible. From the transaction table, it can be observed that the itemset contains a maximum of $4$ items.

So the maximum size is $4$.

#### **(c) Write an expression for the maximum number of size-3 itemsets that can be derived from this data set.**

The number of possible itemsets of size $3$ can be calculated by choosing $3$ items out of the $6$ distinct items.The formula for this is $\binom{6}{3}$, which equals $20$.

#### **(d) Find an itemset (of size $2$ or larger) that has the largest support.**

Support is calculated as the support count divided by the total number of transactions, so we only need to compute the support count for each itemset. The support count represents the frequency of occurrence of an itemset. I’ve written a piece of code to calculate the support count for itemsets of size $2$ or greater. The calculation results are as follows:

<img src="/Users/gnociew/Library/Application Support/typora-user-images/image-20250421233507783.png" alt="image-20250421233507783" style="zoom:39%;" />

Therefore, the itemset with the maximum support is {Butter, Bread}, with a support of $\frac{5}{10}=0.5$.

#### **(e) Find a pair of items, a and b, such that the rules $\{a\} \rightarrow \{b\}$ and $\{b\} \rightarrow \{a\}$ have the same confidence.**

The confidence of a rule $X\rightarrow Y$ is calculated as:
$$
\text{Confidence}(X\rightarrow Y) = \dfrac{\sigma(X\cup Y)}{\sigma(X)}
$$
where $\sigma$ represents the Support Count. For $\{a\} \rightarrow \{b\}$ and $\{b\} \rightarrow \{a\}$ to have the same confidence, the following condition must hold:
$$
\begin{align}
\dfrac{\sigma(\{a\}\cup \{b\})}{\sigma(\{a\})} &= \dfrac{\sigma(\{a\}\cup \{b\})}{\sigma(\{b\})} \\
\sigma(\{a\}) &= \sigma(\{b\})
\end{align}
$$
The computed values are:

- $\sigma (\{\text{Milk}\})=5,\quad \sigma (\{\text{Beer}\})=4,\quad \sigma (\{\text{Diapers}\})=7$

  $\sigma (\{\text{Bread}\})=5,\quad \sigma (\{\text{Butter}\})=5, \quad \sigma (\{\text{Cookies}\})=4$

Therefore, the pairs that are satisfy the condition are $(\text{Milk},\ \text{Bread})$, $(\text{Milk},\ \text{Butter})$ and $(\text{Bread},\ \text{Butter})$.

###  2. List the following itemsets (s=0.3):

<img src="/Users/gnociew/Library/Application Support/typora-user-images/image-20250424162219174.png" alt="image-20250424162219174" style="zoom:66%;" />

#### **(a) all maximal frequent itemsets;**

Maximal frequent itemsets refer to frequent itemsets for which no immediate superset is frequent.

<img src="/Users/gnociew/Library/Application Support/typora-user-images/image-20250424170830844.png" alt="image-20250424170830844" style="zoom:40%;" />

Frenquent itemsets:

- {a}($5$),  {b}($7$),  {c}($5$),  {d}($9$),  {e}($6$)
- {a, b}($3$),  {a, d}($4$),  {a, e}($4$),  {b, c}($3$),  {b, d}($6$),  {b, e}($4$),  {c, d}($4$),  {d, e}($6$)
- {a, d, e}($4$),  {b, d, e}($4$)  

Maximal frequent itemsets:

- {a, d, e},  {b, d, e}  
- {a, b},  {b, c},  {c, d}

#### **(b) all closed frequent itemsets;** 

Closed frequent itemsets refers to frequent itemsets for which no immediate superset has the **same count** (> 0).

Closed frequent itemsets:

- {a, d, e}$(4)$,  {b, d, e}$(4)$
- {a, b}$(3)$,  {b, c}$(3)$  ,{b, d}$(6)$,  {c, d}$(4)$,  {d, e}$(6)$
- {a}($5$),  {b}($7$),  {c}($5$),  {d}($9$)

####  **(c) frequent but neither maximal nor closed itemsets.**

- {e}, {a, d},  {a, e},  {b, e}

### 3. The Apriori algorithm uses a hash tree data structure to efficiently count the support of candidate itemsets. Consider the hash tree for candidate 3-itemsets shown below.

<img src="/Users/gnociew/Library/Application Support/typora-user-images/image-20250424173431636.png" alt="image-20250424173431636" style="zoom:70%;" />

#### **(a) Given a transaction that contains items {1,3,4,5,8}, which of the hash tree leaf nodes will be visited when finding the candidates of the transaction?**

![image-20250424191828256](/Users/gnociew/Library/Application Support/typora-user-images/image-20250424191828256.png)

The figure above shows the complete hash tree traversal process. As shown in the diagram, leaf nodes **L1, L3, L5, L9, and L11** will be visited when finding the candidates of the transaction.

#### **(b) Use the visited leaf nodes in part (a) to determine the candidate itemsets that are contained in the transaction {1,3,4,5,8}.**

{1, 4, 5}, {1, 5, 8}, {4, 5, 8}