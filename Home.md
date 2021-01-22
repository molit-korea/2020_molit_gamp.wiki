1. 감염경로 top10
2. 연령별 확진자 수
3. 접촉자와 확진자 수의 상관관계
4. 지역별 감염 순위
5. 지역별 감염자 수


본 저작물의 저작권은 Apache License v2.0을 따릅니다


***

<pre>
<code>
setwd("C:\\Users\\PC\\Desktop\\DACON\\COVID_19")

#데이터 가져오기
Case &lt;- read.csv("Case.csv",fileEncoding = "UTF-8-BOM")
PatientInfo &lt;- read.csv("PatientInfo.csv",fileEncoding = "UTF-8-BOM")
Policy &lt;- read.csv("Policy.csv",fileEncoding = "UTF-8-BOM")
Region &lt;- read.csv("Region.csv",fileEncoding = "UTF-8-BOM")
Time &lt;- read.csv("Time.csv",fileEncoding = "UTF-8-BOM")
TimeAge &lt;- read.csv("TimeAge.csv",fileEncoding = "UTF-8-BOM")
TimeGender &lt;- read.csv("TimeGender.csv",fileEncoding = "UTF-8-BOM")
TimeProvince &lt;- read.csv("TimeProvince.csv",fileEncoding = "UTF-8-BOM")
</code>
</pre>

<pre>
<code>
#라이브러리
library(dplyr)
library(ggplot2)
</code>
</pre>

<pre>
<code>
#지역별로 확진자 수 시각화
#대구는 최대값이 6000이라서 따로 그림.
data &lt;- TimeProvince %>% filter(province == "대구") %>% select(date,confirmed,province)
ggplot(data,aes(x=date,y=confirmed,group=province)) + geom_line()

data &lt;- TimeProvince %>% group_by(province) %>% select(date,confirmed) %>% data.frame()
data &lt;- data[!(data$province == "대구"),]

ggplot(data,aes(x=date,y=confirmed,group=province,colour=province)) + geom_line() + 
  facet_wrap(~ province) + theme_bw() + theme(axis.text.x = element_text(size=1,angle=45))

</code>
</pre>

<pre>
<code>
Adding missing grouping variables: `province`
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452251-589c1680-5cc1-11eb-9402-28e4645466ca.png)

![](https://user-images.githubusercontent.com/38639197/105452302-70739a80-5cc1-11eb-814e-b67f4b35e306.png)

<pre>
<code>
#감염경로 top10
Case %>% group_by(infection_case) %>% summarise(top=n()) %>% arrange(desc(top)) %>% head(10)
</code>
</pre>

<pre>
<code>
`summarise()` ungrouping output (override with `.groups` argument)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452348-83866a80-5cc1-11eb-96ac-8d3a4980ce98.png)

<pre>
<code>
#연령별 확진자 수
data &lt;- TimeAge %>% group_by(age) %>% data.frame()
ggplot(data,aes(x=date,y=confirmed,group=age,colour=age)) + geom_line() + 
  facet_wrap(~ age) + theme_bw()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452393-9600a400-5cc1-11eb-8e22-4d69b7fc8bde.png)

<pre>
<code>
#접촉자,확진자 상관관계
Y &lt;- PatientInfo %>% group_by(infected_by) %>% summarise(infected_by_sum=n()) %>% data.frame()
X <-&lt;- data.frame(PatientInfo$patient_id,PatientInfo$contact_number)
colnames(X) &lt;- c("infected_by","contact_number")
Y$infected_by &lt;- as.numeric(Y$infected_by)
X$contact_number &lt;- as.numeric(X$contact_number)

data &lt;- merge(X,Y,key="infected_by")
data &lt;- na.omit(data)
data &lt;- data %>% group_by(contact_number) %>% summarise(infected_by_average=mean(infected_by_sum))
ggplot(data,aes(x=contact_number,y=infected_by_average)) + geom_line()

</code>
</pre>

<pre>
<code>
`summarise()` ungrouping output (override with `.groups` argument)
`summarise()` ungrouping output (override with `.groups` argument)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452435-ac0e6480-5cc1-11eb-9e30-ab72f38becb6.png)


<pre>
<code>
`summarise()` ungrouping output (override with `.groups` argument)
`stat_bin()` using `bins = 30`. Pick better value with `binwidth`.
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452479-be889e00-5cc1-11eb-9ef3-83876001c69a.png)

<pre>
<code>
#지역별 감염 순위
PatientInfo$confirmed_date &lt;- as.Date(PatientInfo$confirmed_date)
data3 &lt;- PatientInfo %>% group_by(province) %>% summarise(sum=n()) %>% arrange(desc(sum)) %>% data.frame()
</code>
</pre>

`summarise()` ungrouping output (override with `.groups` argument)

<pre>
<code>
#세로그래프 버전
plot1 &lt;- ggplot(data=data3, aes(x=reorder(province,sum),y=sum)) + 
  geom_bar(stat='identity') + 
  theme(axis.text.x = element_text(angle = 90)) +
  labs(x='province', y='sum',title='지역별 감염자 수') +
  geom_text(aes(label=sum), size=5, hjust=1.25, color='blue')
plot1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452562-de1fc680-5cc1-11eb-8baa-1e1892c9b9f7.png)

<pre>
<code>
#가로그래프 버전
plot2 &lt;- ggplot(data=data3, aes(x=reorder(province,-sum),y=sum)) + 
  geom_bar(stat='identity') + coord_flip() +labs(x='province', y='sum',title='지역별 감염자 수') + 
  geom_text(aes(label=sum), size=3, hjust=1.25, color='#FFFFFF')
plot2
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452562-de1fc680-5cc1-11eb-8baa-1e1892c9b9f7.png)

<pre>
<code>
#가장 감염자 수가 많은 지역 4개를 그래프에 표시
top4 &lt;- c('서울','경상북도','경기도','인천')
plot2 + geom_bar(data=data3[data3$province==top4, ], aes(x=province, y=sum), fill='#5CBED2', stat='identity') + 
  geom_text(aes(label=sum), size=3, hjust=1.25, color='#FFFFFF')
</code>
</pre>

<pre>
<code>
Warning message in `==.default`(data3$province, top4):
"두 객체의 길이가 서로 배수관계에 있지 않습니다"Warning message in is.na(e1) | is.na(e2):
"두 객체의 길이가 서로 배수관계에 있지 않습니다"
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452658-090a1a80-5cc2-11eb-91a2-e38e3f05ac05.png)


<pre>
<code>
#서울시의 구별 감염자 수
top1 &lt;- PatientInfo %>% filter(province==top4[1]) %>% group_by(city) %>% summarise(sum=n()) %>% data.frame()
top_plot1 &lt;- ggplot(data=top1, aes(x=reorder(city,-sum),y=sum)) + 
  geom_bar(stat='identity') + coord_flip() +labs(x='city', y='sum',title='시군구별 감염자 수') + 
  geom_text(aes(label=sum), size=3, hjust=1.25, color='#FFFFFF')
top_plot1
</code>
</pre>

<pre>
<code>
`summarise()` ungrouping output (override with `.groups` argument)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452727-2939d980-5cc2-11eb-9459-d85caa993ba6.png)

<pre>
<code>
#경상북도의 시별 감염자 수
top2 &lt;- PatientInfo %>% filter(province==top4[2]) %>% group_by(city) %>% summarise(sum=n()) %>% data.frame()
top_plot2 &lt;- ggplot(data=top2, aes(x=reorder(city,-sum),y=sum)) + 
  geom_bar(stat='identity') + coord_flip() +labs(x='city', y='sum',title='시군구별 감염자 수') + 
  geom_text(aes(label=sum), size=3, hjust=1.25, color='#FFFFFF')
top_plot2

</code>
</pre>

<pre>
<code>
`summarise()` ungrouping output (override with `.groups` argument)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452775-3fe03080-5cc2-11eb-96a2-0bcc4ac419e7.png)

<pre>
<code>
#경기도의 구별 감염자 수
top3 &lt;- PatientInfo %>% filter(province==top4[3]) %>% group_by(city) %>% summarise(sum=n()) %>% data.frame()
top_plot3 &lt;- ggplot(data=top3, aes(x=reorder(city,-sum),y=sum)) + 
  geom_bar(stat='identity') + coord_flip() +labs(x='city', y='sum',title='시군구별 감염자 수') + 
  geom_text(aes(label=sum), size=3, hjust=1.25, color='#FFFFFF')
top_plot3
</code>
</pre>

<pre>
<code>
`summarise()` ungrouping output (override with `.groups` argument)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452868-6736fd80-5cc2-11eb-9bf0-7efdcf64230e.png)

<pre>
<code>
#인천의 구별 감염자 수
top4 &lt;- PatientInfo %>% filter(province==top4[4]) %>% group_by(city) %>% summarise(sum=n()) %>% data.frame()
top_plot4 &lt;- ggplot(data=top4, aes(x=reorder(city,-sum),y=sum)) + 
  geom_bar(stat='identity') + coord_flip() +labs(x='city', y='sum',title='시군구별 감염자 수') + 
  geom_text(aes(label=sum), size=3, hjust=1.25, color='#FFFFFF')
top_plot4

</code>
</pre>

<pre>
<code>

`summarise()` ungrouping output (override with `.groups` argument)

</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105453336-51760800-5cc3-11eb-9430-1d5736a9eec7.png)


<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>