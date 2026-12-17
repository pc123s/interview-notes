汇丰面试题库：

# question1: 计算留存客户数

You are given a transactions table containing customer_id, transaction_id, transaction_date, and amount.

Write a SQL query to calculate the monthly customer retention rate.

A retained customer is someone who made at least one transaction in both the previous month and the current month.

给你一张 `transactions` 表，包含以下字段：

- `customer_id`：客户 ID
- `transaction_id`：交易 ID
- `transaction_date`：交易日期
- `amount`：交易金额

请写一条 SQL，计算**每月客户留存率（monthly customer retention rate）**。

**留存客户（retained customer）的定义是： 某个客户在上个月**至少有一笔交易，并且在**这个月**也至少有一笔交易。

```sql
WITH monthly_customers AS (
    -- 先去重：每个客户每个月只保留一条记录
    SELECT DISTINCT
        customer_id,
        DATE_TRUNC('month', transaction_date) AS txn_month
    FROM transactions
)
# 从 transactions 查询每个月的用户id。
```

大致的数据如下：

原始表：

| customer_id | transaction_id | transaction_date | amount |
| ----------- | -------------- | ---------------- | ------ |
| A           | 1              | 2024-01-10       | 100    |
| A           | 2              | 2024-02-15       | 200    |
| A           | 3              | 2024-02-20       | 50     |
| B           | 4              | 2024-01-05       | 80     |
| B           | 5              | 2024-03-10       | 120    |
| C           | 6              | 2024-02-01       | 60     |
| C           | 7              | 2024-03-03       | 90     |
| D           | 8              | 2024-02-08       | 70     |
| D           | 9              | 2024-03-15       | 110    |
| E           | 10             | 2024-03-20       | 130    |

DATE_TRUNC 是把日期统一到月份，比如。

| customer_id | transaction_date |
| ----------- | ---------------- |
| A           | 2024-02-03       |
| A           | 2024-02-15       |
| A           | 2024-02-20       |

通过上面的代码变为：

| customer_id | txn_month  |
| ----------- | ---------- |
| A           | 2024-02-01 |
| A           | 2024-02-01 |
| A           | 2024-02-01 |

通过distict变为

| customer_id | txn_month  |
| ----------- | ---------- |
| A           | 2024-02-01 |





```sql
-- 第一步：先找出“连续两个月都活跃”的客户明细
retained_detail AS (
    SELECT
        curr.customer_id,
        prev.txn_month AS prev_month,
        curr.txn_month AS curr_month
    FROM monthly_customers curr
    JOIN monthly_customers prev
        ON curr.customer_id = prev.customer_id
       AND curr.txn_month = prev.txn_month + INTERVAL '1 month'
)
# retained_detail 代表一个中间表或者临时表的名字

```

 curr 表为：

| curr.customer_id | curr.txn_month |
| ---------------- | -------------- |
| A                | 2024-01-01     |
| A                | 2024-02-01     |
| B                | 2024-01-01     |
| B                | 2024-03-01     |
| C                | 2024-02-01     |
| C                | 2024-03-01     |
| D                | 2024-02-01     |
| D                | 2024-03-01     |
| E                | 2024-03-01     |

prev 表为:

| prev.customer_id | prev.txn_month |
| ---------------- | -------------- |
| A                | 2024-01-01     |
| A                | 2024-02-01     |
| B                | 2024-01-01     |
| B                | 2024-03-01     |
| C                | 2024-02-01     |
| C                | 2024-03-01     |
| D                | 2024-02-01     |
| D                | 2024-03-01     |
| E                | 2024-03-01     |

通过查询得到

retained_detail

| customer_id | prev_month | curr_month |
| ----------- | ---------- | ---------- |
| A           | 2024-01-01 | 2024-02-01 |
| C           | 2024-02-01 | 2024-03-01 |
| D           | 2024-02-01 | 2024-03-01 |

通过第一步我们能得到哪些人是留存客户。

```sql
-- 第二步：再按当前月统计留存客户数
retained_customers AS (
    SELECT
        curr_month AS month,
        COUNT(DISTINCT customer_id) AS retained_customers
    FROM retained_detail
    GROUP BY curr_month
)
```

那么统计后变为：

retained_customers表

| month      | retained_customers |
| ---------- | ------------------ |
| 2024-02-01 | 1                  |
| 2024-03-01 | 2                  |

**Follow-up Questions:**

· What happens if a customer makes multiple purchases in one month?

· How would you optimize the query for millions of transactions?

· How is retention different from repeat purchase rate?



## 1、**如果一个客户在同一个月里买了很多次，会怎么样？**

if  a customer makes multiple purchases in one month ,they still count as an active customer for that month.why,for retention,we only care whether the customer was active in the month, not how many times they purchased.



## 2、**如果这张表有几百万条甚至更多交易数据，你会怎么优化这条 SQL？**

优化方法 1：建立月活跃中间表

```sql
CREATE TABLE customer_monthly_activity AS
SELECT DISTINCT
    customer_id,
    DATE_TRUNC('month', transaction_date) AS txn_month
FROM transactions;
```

好处
减少数据量
避免每次都重复 DATE_TRUNC + DISTINCT
后续 JOIN 更快

optimization method 1:build tmp table customer_monthly_activity to reduce query data,avoid repeat query

date_trunc and distinct and has faster join for next query.

优化方法2：建立索引

在明细表上

```sql
CREATE INDEX idx_transactions_customer_date
ON transactions (customer_id, transaction_date);
```

这个有助于：

客户查交易

按日期筛选

做月级聚合更高效。

在月活跃表上

```sql
CREATE INDEX idx_monthly_customer_month
ON customer_monthly_activity (customer_id, txn_month);
```

optimization method 2:create index

we can create index in idx_transaction_customer table and customer_month table.

优化方法3：建立分区

如果表非常大，最好按照日期分区，比如 `transaction_date`  月份去分。

- 查 2024 年数据，只扫描 2024 年分区
- 查最近 12 个月，只扫描最近 12 个分区

optimation method 3:build partition by month and year if table is very large,for example we can only scan 2024 year's partition if we want search 2024 year's data, we can scan recent 12 month partition if we want to search recent 12 month data.

优化方法4：限制查询时间

比如查询时只看最近12个月的。

```sql
WHERE transaction_date >= CURRENT_DATE - INTERVAL '12 months'
```

optimation method 4: restrict query time range,for example ,only query data from most recent 12 months.

## 3、 How is retention different from repeat purchase rate?

留存率代表的是是否连续购买的客户，比如一个客户在1月买了，在2月也买了，代表这个客户有留存，重复购买率代表这个用户是否重复下单，比如一个客户总共下单2次，他就是重复客户。

retention means whether customers come back and stay active across time periods,such as month over month.Repeat purchase rate means whether customers have more than one purchase,it doesn't require continuity in customer's purchasing  behavior.





# **Q 2 Top Performing Products（9 min）**

**Interviewer Question:**

You have a sales table containing product_id, category, sale_date, and revenue.

Write a SQL query to identify the top three products by total revenue within each category over the last six complete calendar months.

**找出最近完整的 6 个日历月内，每个 category 按总收入（total revenue）排名前 3 的产品。**

1. 先筛选时间范围

不是“最近 180 天”，而是：**最近 6 个完整自然月**

比如今天如果是 **2024-08-15**，那“最近完整的 6 个日历月”就是：

- 2024-02
- 2024-03
- 2024-04
- 2024-05
- 2024-06
- 2024-07

**不包含 2024-08**，因为 8 月还没结束，不是完整月。

2. 按产品汇总收入要按：category、product_id分组，然后算：

SUM(revenue) = 这个产品在这 6 个月内的总收入

3、每个 category 里找前 3 名
不是全表前 3， 而是：

每个 category 各自选 revenue 最高的 3 个 product

这通常要用 窗口函数 ROW_NUMBER() / RANK() / DENSE_RANK() 来做。

```
with product_revenue AS (
	select category,product_id, sum(avenue) as total_avenue 
	from sales
	where sales_date >= DATE_TRUNC('month',CURRENT_DATE)-INTERVAL '6 month'
	AND sales_date<DATE_TRUNC('month',CURRENT_DATE)
	GROUP BY category,product_id
)
```

先选出每个商品的总收入

假设原始表为：

| product_id | category    | sale_date  | revenue |
| ---------- | ----------- | ---------- | ------- |
| P1         | Electronics | 2024-01-10 | 120     |
| P1         | Electronics | 2024-02-05 | 200     |
| P1         | Electronics | 2024-03-12 | 150     |
| P2         | Electronics | 2024-02-20 | 300     |
| P2         | Electronics | 2024-06-18 | 250     |
| P3         | Electronics | 2024-04-02 | 400     |
| P3         | Electronics | 2024-07-09 | 100     |
| P4         | Electronics | 2024-05-01 | 350     |
| P5         | Electronics | 2024-07-15 | 500     |
| P6         | Electronics | 2024-08-03 | 600     |
| P7         | Clothing    | 2024-02-11 | 80      |
| P7         | Clothing    | 2024-05-21 | 120     |
| P8         | Clothing    | 2024-03-08 | 200     |
| P8         | Clothing    | 2024-06-30 | 150     |
| P9         | Clothing    | 2024-04-14 | 300     |
| P10        | Clothing    | 2024-07-07 | 250     |
| P11        | Clothing    | 2024-01-25 | 500     |
| P12        | Clothing    | 2024-08-01 | 100     |

where以后1月和8月的就不见了

被去掉 2024-08 的数据

因为 8 月还不是完整月：

| product_id | category    | sale_date  | revenue |
| ---------- | ----------- | ---------- | ------- |
| P6         | Electronics | 2024-08-03 | 600     |
| P12        | Clothing    | 2024-08-01 | 100     |



------

WHERE 之后剩下的表，

| product_id | category    | sale_date  | revenue |
| ---------- | ----------- | ---------- | ------- |
| P1         | Electronics | 2024-02-05 | 200     |
| P1         | Electronics | 2024-03-12 | 150     |
| P2         | Electronics | 2024-02-20 | 300     |
| P2         | Electronics | 2024-06-18 | 250     |
| P3         | Electronics | 2024-04-02 | 400     |
| P3         | Electronics | 2024-07-09 | 100     |
| P4         | Electronics | 2024-05-01 | 350     |
| P5         | Electronics | 2024-07-15 | 500     |
| P7         | Clothing    | 2024-02-11 | 80      |
| P7         | Clothing    | 2024-05-21 | 120     |
| P8         | Clothing    | 2024-03-08 | 200     |
| P8         | Clothing    | 2024-06-30 | 150     |
| P9         | Clothing    | 2024-04-14 | 300     |
| P10        | Clothing    | 2024-07-07 | 250     |

今天的日期为08-03，那么1月和8月被排除，得到的为中间2-7月的数据。再按照category+product_id进行分类

| category    | product_id | total_revenue |
| ----------- | ---------- | ------------- |
| Electronics | P1         | 350           |
| Electronics | P2         | 550           |
| Electronics | P3         | 500           |
| Electronics | P4         | 350           |
| Electronics | P5         | 500           |
| Clothing    | P7         | 200           |
| Clothing    | P8         | 350           |
| Clothing    | P9         | 300           |
| Clothing    | P10        | 250           |

```
ranked_products As (
	select category,product_id,total_revenue 
	ROW_NUMBER over (
		PARTITION BY category
		ORDERED BY total_revenue desc
	) AS rn
	from product_revenue
)
```

| category    | product_id | total_revenue | rn   |
| ----------- | ---------- | ------------- | ---- |
| Electronics | P2         | 550           | 1    |
| Electronics | P3         | 500           | 2    |
| Electronics | P5         | 500           | 3    |
| Electronics | P1         | 350           | 4    |
| Electronics | P4         | 350           | 5    |
| Clothing    | P8         | 350           | 1    |
| Clothing    | P9         | 300           | 2    |
| Clothing    | P10        | 250           | 3    |
| Clothing    | P7         | 200           | 4    |

最后再查询一次

```
select category,product_id,total_revenue 
from ranked_product
where limit 3
ORDER BY product_id,rn desc. 
```



## · What is the difference between RANK(), DENSE_RANK(), and ROW_NUMBER()?

ROW_NUMBER(),ROW_NUMBER() 的特点是：不给并列相同名次，而是强行每一行一个唯一编号

假设按 revenue 降序排名：

| product | revenue |
| ------- | ------- |
| A       | 500     |
| B       | 400     |
| C       | 400     |
| D       | 300     |

如果用 `ROW_NUMBER()`，结果是：

| product | revenue | row_number |
| ------- | ------- | ---------- |
| A       | 500     | 1          |
| B       | 400     | 2          |
| C       | 400     | 3          |
| D       | 300     | 4          |

可以看到：

- B 和 C 的 revenue 一样
- 但还是一个排第 2，一个排第 3

RANK() 的特点是：

并列的行给相同名次，但后面的名次会跳号。

`DENSE_RANK()` 的特点是：

**并列的行也给相同名次，但后面的名次不跳号。**

还是同一个例子，结果为：

| product | revenue | dense_rank |
| ------- | ------- | ---------- |
| A       | 500     | 1          |
| B       | 400     | 2          |
| C       | 400     | 2          |
| D       | 300     | 3          |

· How would you handle products with identical revenue?

你如何处理产品拥有相同的收入的问题。

如果产品希望有相同的排名，则使用rank和dense_rank,即收入一样，两者的排名并列，如果希望用到不同的排名，则需要使用row_number去做排序。

if product have identical revenue,i will handle that based on business rule.if rule required same rank,i will use rank or dense_rank,it will offer same rank if product has same revenue,if question recommand return exactly three product ordered by revenue i will use row_number and order by prodcut_id

# **Part 2. Data Science Deep Dive（30 min）**

## A bank wants to predict whether a customer will default on a loan within the next 12 months.How would you design a machine learning solution from data preparation to model evaluation?

**银行如何设计一个“预测客户未来12个月是否会贷款违约”的机器学习解决方案**。

#### Prediction target

This is a **binary classification** problem:

- **1 = Default within 12 months**
- **0 = No default within 12 months**

Business use cases(业务应用场景)

The predictions may be used for:

- loan approval/rejection（贷款申请/拒绝贷款申请）
- risk-based pricing（风险差异化定价）
- credit limit assignment（授信额度分配）
-   high-risk customers dectect（高风险用户识别）

#### Key business questions

- What exactly defined as “default”?
  Examples: credict card 90+ days past due, charged off, legal collections(法律催收), bankruptcy（破产）.
- At what time is prediction made?（在哪个节点预测）
  Examples: at loan origination（贷款申请）, monthly portfolio review(月度资产审核), credit line increase request（额度提升申请）.

first,we need to collect data,predict is a person whether loan default in next 12 month.

**Observation date**:a time point such as january 1 2024

**target window**:12 month period starting from january 1,2024

**target**:customer whether default.

#### collect data

in my perspective,first step is to collect relevant variaty about default.data can be divide into two part:internal banking data and external data 

##### internal banking data:

customer's age

customer's  education level

customer's basic infomation

acccount balance

repayment history

default record

usage of credit card

customer saving

whether having default in other bank or app



##### external data:

credit report 

credit score in app for example alipay

industory and regional economic data 



#### build data:

we can build train data when you had finished collected data,as a person whether default in next 12 month as predict ,we can give a label y,  all kinds of behavior data in recent 12 month such as data we collect internal bank data and external bank data.

#### prepare progress:

numeric progress

we should transforer text and unstructured data into numeric data.for example usage of credit card can tranfer into frequency such as twice in a week,fifth in a month , some variables can be converted into binary(0/1) variables,such as  whether the customer is married,the others can be converted into discrete numerical variables,such as income level, income can be group into four level 1000-2000,2000-5000,5000-10000,over 10000,every level can codeed as 1,2,3,4.

outlier data handing

secode step is anomalous data handing,such as outlier data handing,missing value handing.

for missing value handing,we can fill them using the mode 、median or mean value.some variables

has skewed distribution,for example income ,loan amount and acount balance may have  extreme values.

the method for handing these is quantile-based trunction and log -transformation.

third step:feature standard

to accelerate model training and eliminate scales differeneces among variables,we need to apply standardization to certain numeric variables. common methods include z-score standardization and min-max  normalization.



#### choose model and train

we have preprocess the all data,now we have two components , X and Y,x is all kinds of varieables that may affect whether customer defaults,such as income,age,education level.Y is label that a people default in next 12 months.

we can use various models to fit the data,including machine learning models such as svm、logistic regression an trees-based model(random forest、xgboost). we can use deep learning models,such as transformer、textrnn for model fitting.

before train,we should hand some problem:

issue 1:imbalanced data.the  colleced data can be divided into two groups:defaults or not defaults.the amount of non-defaults is much large than defaults which is imbalanced.it can be solved using following methods:

1、oversampling:repeat extract defaults samples to train data until default and non-default to  balance.

2、weight loss：through increase penalty for  misclassifying the minority class-default cases so that the difference in class sizes is balanced.



issue 2: dataset splitting.we need to divide the dataset into traing set、test set and a validation set ,for default prediction task,we should not split the data randomly,it is better split it by time.for example we can use data from 2020-2024 as training set,data from 2025 as test set,and data from 2026 as validation set.



#### select evaluation metrics:

we need chooes approriate evaluation metrics:

(1)  loss,we should concentrate on loss decrease steadily when train model

(2) precision、recall、confuss metrix 、auc，we can use these metrics  to evaluate the trained models and determine which model is best-performing model.





question:

### · How would you handle highly imbalanced default data?

 for handing imbalanced default data:

1、 to create data make data balance.such as oversampling or undersampling. oversampling:copy default sample to increase percent of default in train data. undersampling(reduce the sampling probability of non-default cases to balance the train data )

2、don't only concentrate on precision,recall and f1 is important,recall can be represent how many sample be detected in real default group

3、class weight:give more weight in minority sample make model have more attention on these sample when training

4、create data such as smote.

5、adjust threhold between default and non-default.don't use 0.5 to distinguish default or non-default 



### · Why might Logistic Regression be preferred over XGBoost?

1、logistic regression offers stronger interpretability than xgboost,each variable has a corresponding coefficient, a positive and higher coefficient means has positive and stronger influence to default.such as positive coefficient in income means higher income lower probability of default.

2、logistic regression has fewer parameters and  trains faster.

3、we focus more on probability of default and  logsitic regression is inherenetly a probabilistic model.so it naturally provides an estimate of probability of default.

4、it is also easier to control the direction of the variables an bussiness logic ,for example. the higher a person's income ,the lower their probability of default.the relationship can be directly reflected through the coefficients and results.

in conlusion,if logistic regreesion has excellent performance in data ,we prefer to choose it ,if data is too big or model fails  to converage we may choose xgboost.



#### How would you explain model predictions to business stakeholders?  （你怎么向你的商业客户解释模型的预测）

1、first model predict,if the model outputs a probability of 0.8.it means that based on person's past behavior there is an 80% chance that they may default.or you can explain to business stakeholder,based on threhold between default or non-default ,this customer may be claasified as a high-risk customer.

2、coefficient of variable,if coeffiecient is  positve means  higger value is associated with higher probability of default. if coefficient if negative means that a higher value is associated with lower probability 

3、choose variables with the largest coefficients ,such income number of defaults at other banks,if customer be classify as default we can explain they may have lower income or a higher number of defaults at other banks 







## Your machine learning model achieves 98% accuracy on training data but only 75% accuracy on test data.What might be causing this difference, and how would you address it?（你的机器学习在训练集有95%的正确率，但是在测试集上只有75%，什么造成了这个的区别，你将如何解决它）

​           this phenomenon is called overfit in accademy,overfitting means that model learning the trainning data too well,whic greatly reduces it's generalizability and leads to poor performance on test set.

there are several reasons for this:

1、model is too complicated ,such as too many parameters ,too deep in tree model,too many network layers

2、there is too little training data

3、train data may have noisy or contain mislabeled samples

haw to solve these problem:

1、simply model,reduce the network laryer or prune the tree model.

2、use l1 or l2 regularization

3、use dropout

4、 collected more trian data or use data augmentation

5、use early stoping during training



## · How do L1 and L2 regularization differ?

 L1 regularization is adds absolute values of the model parameters after the loss function,helping prevent overfitting.

L2 regularization is add  sum if squared values of model parameters to loss function.

L1 regularization tends to produce sparse solution,driving some  parameters to exactly zero,L2 tends to shrink the coeffience of parameters.

so L1 fit to feature chooes,delete some feature not important,L2 fit to prevent some coeffienct is too large.

in conclusion: l2 regularization shrinks the parameters overall but not drive them to zero,whic helps improve model stability,L1 regularization drive some parameters to zero which is suitable for feature selection.



- **L1 正则化：让一部分参数直接变成 0，适合特征选择**
- **L2 正则化：让参数整体变小但通常不为 0，适合提升模型稳定性**



## · Would adding more data always improve performance?

​      no,the conclusion is not right.add data has a certain help but not always improve.

​      first,add data make sure the quality of data ,if contained much mislead data 、 repeate data or   inrelevant data in train data can degrade model's performance.

​      second,it is not about simply adding more data,but adding more diverse samples to improve the model's generalizability

​	third,check whether the size of the dataset maches the model parameters,sometimes the problem is not the dataset itself,but that the model is too simple. 





## **Q2.3 Model Monitoring**:A fraud detection model has been deployed for six months. Its prediction performance has gradually declined.How would you investigate the problem?(一个欺诈模型已经上线了6个月了，它的预测效果已经逐渐下降了，你将怎么处理这个问题)



1、first we should check features.we should check features in the recent online data is wether same to  the model's train data,if it has large difference between them we should recollect data and train model again.

2、we shoulod check the feature processing for online data is complete,for example.are there any missing value in data,or data calculated using a different logic?

3、check whether add some new feature match new fraud target, maybe have some new fraud methon which have new feature we have not fed to model.

4、check decline of performance is across all regions or only in certain areas or groups.if decline is limited to specific groups or regions,we can build new trainning data tailored to those particular areas or groups.



## How would you decide when to retrain the model?

​          i will decide whether to retrain the model based on changes in feature drift or evaluation metrics.\

1、i will continue to monitoring the evaluation metrics such as precision、recall、auc，if these evaluation metrics drop significantly i will retrain model.

2、extracted mislabeled sample,check whether had large differencen in feature between online data and trained ,if it has large difference,we should remake feature engineering 

3、check whether  accumulated enough new sample,i will retrain the model every quarter or every six months or once enough new data accumulated,rather than retrain immediately if model has problem



## How do you distinguish overfitting from underfitting? (如何区分过拟合和欠拟合)

overfitting means model have excellent performance in train data but have bad performance in test-set or val-set,it means model is too complicated or model learns  not only the underlying patterns but also the noise,which leads to poor generalization

the reaseon of leading to underfitting  are as follow:

(1) model is too complicated

(2) model trained too long

(3) have too much features but not important to label y

underfitting means model is too simple to learn knowledge in train-set,which leads to have poor performance in train-set and test-set.

the reaseon of leading to underfitting  are as follow:

(1) model is too simple

(2) train data is too small 

(3) model hasn't been trained long enough.



## How does regularization help?

yes,ragularization can helps model strike a balance between overfitting and generalization, allow it learn the training data well and improveing it's ablity ot generalize. 

regularization can be divided into L1 and L2 regularization,their underlying logic is same,prevent parameters from growing too fast ,L1 adds absolute value in parameters and L2 is add sum of their square.l



## Why is feature scaling important in machine learning?（为什么特征缩放在机器学习中很重要）

 the reasons about feature scaling important in machine learning  are as follow:

1、remove the effect of different dimensions effect,different variable diverse is different,for example income diversion from 1000-billion,but age diverse from 0-100.

2、speed up model convergence for algorithms especially for algorithm rely on gradient descent.such as logisc regression、svm 、neural network models.

3、standard dimensions make regularization have better performance;



## What is the difference between standardization and normalization?  (标准化和归一化有什么区别)



stardardization transforms the data into a distribution with a mean zero and std 1.the common methon is z-standardization.

normalization is transform the data into a same distribution,such as 0-1,the common method is min-max normalization



## Which machine learning algorithms are sensitive to feature scaling?

the ML sensitive to feature scaling include following :

1、rely on distance:such knn,k-means,dbscan

2、rely on gradient descent.such logic regression、neutral network

3、need to regularization





## Do tree-based models require feature scaling?

in general,tree-based models don't need to feature scaling,tree-based models split the data based on feature threholds such as whether age is greater than 30,or income is higher than 5000,they only care whether threhold in feature can seperate the data,rather than whether the features are on the same scale.



## What is cross-validation, and why is it important?



**Cross-Validation** is a method to evaluate generalizabilty of model,it will divide data into many folds and takes turns using one of them as the vaildation set.

1) evaluation is more stead and reliable.divide fold only once has random,but using different fold can elimate the random.

2) it help us better evaluate the model's generalizability,since data is split into n folds,if model performs well on each fold,it means model's generalizability is good

3) it fit to small train data

4) cross-validation more suitable for hyperparameters tuning.it'e evaluate metric is so steady when you hyperparameters tuning.



## How does K-Fold Cross-Validation work?

k-fold cross-validation means divided data into k folds,each fold is used once as validation set,while remaining k-1 folds are used for training,this process is repeated k times,at last calculation the mean value of k times result to obtain the final evaluation score.



## When would you use Stratified K-Fold?

 stratified k-fold cross-validation is suitable for classfication problems,esepicially in imbalanced dataset,the general k-fold requirs every fold have same size of data,but stratified k-fold require every fold contained same class distribution as the full dataset.so it can make evaluation score is more reileable and stable.



## What limitations does cross-validation have for time-dependent data?(时间相关的数据使用交叉验证有什么局限性吗)

​       time-dependent data have a characteristics:we can't use future data predict past data,so general cross-validation is not suitable for time-depenedent data because the fold is divided randomly.the limitation is cross-validation result have opitimistic prediction due to using future data for training,so we will use time-series cross-validation if we need to train time-dependent data.



## How would you decide whether to use a simple or complex machine learning model?(你是怎么决定是用简单的的机器学习模型还是复杂的机器学习模型的)

i will decide which model to use based on the follow factor:

1、size of dataset

the larger the dataset,the more complex the model

2、computing resoures in hardware ,generally on mobile devices or computing resources is limited ,i would consider simple model.otherwise,i would use complex,larger model if i have sufficient computing power

3、whether need to explainability,if the business scenerio (include finance、medicine) requires explainabiliity we must use simple model such liner regression,logistic regression. 

4、model has underfitting in training process.





## What factors influence your model selection?

同上。

5、depending on the business scenario and type of task ,for regression problems,i may use models such logistic regression,linear regression,ridge regression.for classfication .i may consider svm、tree model、xgboost and so on.for clustering problem i would consider k-means or dbscan.



## How do you balance interpretability and predictive performance?

its a problem between bussiness decision and risk decision.first i will check the business scenerio whether requires interpretabiliy, i will choose explainabel model such logistic regression or linear regression firstly if interpretability is neccessary.

second,i will use complex model to test the proformance in dataset,such as xgboost,if complex model have large improve in dataset,for example improved the auc by 10%,i will replace model.

third,i will use some support method add explainability,such as  random forest,feature selection,while mainataining a certain level of interpretability,we improve the predictive performance.





## When might a simpler model outperform a complex model?（什么时候一个更简单的模型能比一个复杂的模型表现的更好）



1、when the dataset is small

complex model need big dataset to train, model may overfit when fed to small dataset and learn noise.

2、when the relationship in the dataset is simple

if the underlying pattern is mostly linear or straightforward,a simple model is earier to  find the pattern in it than a more complicated one.  

3、need more explainability

4、only have limited computing resources



## How do you determine whether a machine learning model will generalize well to unseen data?

​	to evaluate whether a model generalizes well,we mainly look at whether it performs well on unseen data or test set that it encounted before,the evaluated metrics are as follow:

1、genearal evaluated metrics in statistic:auc、precsion、recall 、f1、confussed matrix.

2、i will use  均方误差（MSE）、均方根误差（RMSE）、平均绝对误差（MAE）to evaluate the regression model.

3、can use k-fold cross-validation to evaluate how well a model performs



## What validation techniques would you use?

  1、k-fold cross-validation , if a model performed well in k-fold cross-validation that demonstarte model have excellent generalize and stability

2、bench-mark,i will recollect a new test-data that model never encounter and use evalute metrcs to check it's performance, if it have same performance as train-set,i think model's generalizability is satisfactory

3、 **Stratified K-Fold**：if it is a classification task with a imbalanaced classes, i will use stratified k-fold cross-validation.

4、if the task is the time-dependent i will use time-series k-fold.

5、use multiple evaluation metrics rather than looking only at accuracy.we should consider recall、f1、auc

and so on.



## How would you investigate a large gap between training and test performance?

1、overfitting: if it has a large gap between training and test,maybe model  has overfitting,i will check training loss curve decreases smoothly. use L1 L2 regualar to prevent overfitting

2、it is neccssary to check whether there is a large difference in the data distribution between train-set and test-set,if so ,we need to add more training data. (distribution shift)

3、underfitting:if model had poor performance in train-set and test-set that is underfit,we should train model for enough time or replace a complex model



## **How would you identify which features contribute most to a machine learning model's predictions?**

1、use logistic regression 、linear regression、lasso regression,these model have explainability,if coeffience is postive represent the factor have postive influence to prediction ,the larger this value is the greater its contribution to the prediction

2、use random forest,random forest has feature importance function,it can calculate which feature is important based on the votes of each trees.

 3、SHAP：shap can explain each feature's contribution to the prediction and also show the direction of its impact,indicting whether it pushes the prediction higher or lower





## What is the difference between permutation importance and impurity-based importance?(置换重要性和不纯度重要性的区别)

permutaion importance:shuffing the values of feature randomly in the validataion set and measuring how much model's performance drop.the larger the drop.the more important the feature is .it can use any model

impurity-based importance:it is mainly used in tree-based model.it measures how much a feature reduces impurity or entropy,each time it is used to split a node and then aggregate these reduction



in conclusion:permutaion importance is shurring feature and check how much drop in it so as to evaluate the importance of feature,and impurity-based importance use gini or impurity drop to measure the importance of feature.