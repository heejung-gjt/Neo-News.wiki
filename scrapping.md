다음 사이트 기사 스크래핑 로직   
스크래핑 후 딕셔너리로 데이터 변환 -> django를 import받아 모델에 create
```python
import requests
from bs4 import BeautifulSoup
from requests.api import head
import time
from datetime import datetime

import os
import sys
import django
sys.path.append(os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(__file__)) + '/app')))
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
django.setup()



# Dict형태로 변환 함수
def dict_infor(**kwargs):
    context = {}
    for k,v in kwargs.items():
        context[k] = v
    return context
# , 'politics', 'economic', 'foreign', 'culture', 'digital', 'entertain', 'sports'

def parse_daum():
    # insight_news_info = None
    category_list = ['society','economic','politics', 'economic', 'foreign', 'culture', 'digital', 'entertain', 'sports']
    data_list = []
    # i = 0
    for category in category_list:
        for num in range(1,2):
            date = datetime.today().strftime("%Y%m%d")
            response = requests.get(f'https://news.daum.net/breakingnews/{category}?page={num}&regDate={date}')
            soup = BeautifulSoup(response.text, 'html.parser')
            ul = soup.select_one('#mArticle > div.box_etc > ul')
            lis = ul.select('ul > li')
            for li in lis:
                try:
                    title = li.select_one('div > strong > a').text
                    ref = li.select_one('div > strong > a')['href']
                    code = ref.split('/')[4]
                    press = li.select_one('strong > span').text
                    press = press.split('·')
                    press = press[0].strip()
                    preview_img = li.select_one('a > img')['src']
                    news_url = requests.get(ref)
                    news_url_html = BeautifulSoup(news_url.text, 'html.parser')
                    detail_ul = soup.select_one('#mArticle > ul')
                    detail_li = detail_ul.select_one('#mArticle > ul > li.on > a').text.replace('선택됨','').replace('\n','').strip()
                    date = news_url_html.select_one('#cSub > div > span > span > span').text
                    date = date.strip()
                    date_list = date.replace(' ','.').split('.')
                    date_list = ' '.join(date_list).split()
                    date_list = date_list[0]+'-'+date_list[1]+'-'+date_list[2]+' '+date_list[3]
                    date_code = datetime.strptime(date_list,'%Y-%m-%d %H:%M')
                    kakao_img = news_url_html.select_one('#harmonyContainer > section > figure > p > img')['src']
                    timestamp = time.mktime(date_code.timetuple())
                    timestamp = str(timestamp)
                    content = news_url_html.select_one('#harmonyContainer > section')
                    context = dict_infor( press=press,news_code=code, news_category=detail_li, date=date_code, preview_img=preview_img, title=title, content=str(content),ref=ref, created_at = timestamp, kakao_img=kakao_img)
                    data_list.append(context)
                except TypeError:
                    print('error')
                    pass
    
    return data_list
```

```python
@shared_task
def task_scrappy_daum():
    news_list = parse_daum()
    for news in news_list:
        print(news['press'])
        print(Press.objects.filter(name=news['press']))
        if Press.objects.filter(name=news['press']).first():
            if not Article.objects.filter(Q(title=news['title']) | Q(content=news['content'])):
                article = Article.objects.create(
                    press=Press.objects.filter(name=news['press']).first(),
                    potal = Potal.objects.filter(name='다음').first(),
                    category=Category.objects.filter(name=news['news_category']).first(),
                    code=news['news_code'],
                    date=news['date'],
                    preview_img=news['preview_img'],
                    kakao_img =news['kakao_img'],
                    title=news['title'],
                    content=news['content'],
                    ref=news['ref'],
                    counted_at = 0,
                    created_at = news['created_at']
                )
                if not Like.objects.filter(article = article):
                    Like.objects.create(
                    article=article
                    )
    return None
```
