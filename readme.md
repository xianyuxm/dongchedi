# 基于人工智能对懂车帝评论分析
## 背景
> 最近打算买车，为了方便了解汽车的口碑和价格走势，于是做了这个小项目。项目以实用为基本原则，所以部分代码封装效果不是很好，大家在使用过程中需要手动修改一些代码。
> 如果有不懂的可以联系我。
> 
## 项目结构
 ```
├── craw_comment.py # 爬取评论数据
├── data_process.py # 数据处理
├── db_utils.py # 数据库处理工具
├── data_show.py # 展示数据
├── user_reviews.db # 用户评论数据库(如果这个文件不存在，在运行程序时会自动创建，用户不想使用已有数据也可以删除这个文件)
├── README.md # 项目说明
```

## 运行项目
### 运行环境
- python3.9
- ollama（如果没有ollama，也可以调用线上模型，请自行修改代码data_process.py）
### 安装依赖
### 爬取评论
- 在浏览器中打开懂车帝，搜索车型，找到对应的车款，点击车款，跳转到新的页面，页面url中包含车款id，如图：
  ![img_1.png](doc/img_1.png)
- 打开craw_comment.py文件，修改参数，运行文件
```python
if __name__ == '__main__':
    base_url = 'https://www.dongchedi.com/auto/series/score/{carid}-x-S0-x-x-1-{page}'
    carid = 404 # 修改你要爬取的车型id
    url = base_url.format(carid=carid, page=1)
    print(url)
    max_page = query_max_page(url)
    print(f'当前carid：{carid}, 最大页数：{max_page}')
    db = UserReviewDB()
    for i in range(65, int(max_page)):
        url = base_url.format(carid=carid, page=i)
        print(f'开始访问页面：{url}', )
        root = getRoot(url)
        comment_data = parsePageComment(root)
        if comment_data:
            for data in comment_data:
                data['carid'] = carid
                db.insert_review(data)
        time.sleep(10)  # 每页访问间隔5秒
```
运行项目需要尽量安装python3.9及以上版本，并且安装以下依赖包：

### 处理评论数据
> 通过大模型来对评论中的数据进行提取
- 打开data_process.py文件，修改参数，运行文件
```python
if __name__ == '__main__':
    # 初始化分析器
    analyzer = OllamaCommentAnalyzer(ollama_url='http://127.0.0.1:11434/api/chat', model_name='qwen3:30b-a3b')
    review_db = UserReviewDB()
    
    # 修改你要处理的车款id
    reviews = review_db.get_reviews_by_carid('3476') 
    analyzer_db = CommentAnalysisDB()
    for review in reviews:
        try:
            commit = analyzer_db.get_analysis_by_commit_id(review['id'])
            if commit:
                print(f"{commit}已经分析过了，跳过...")
                continue
            review_content = review['review_content']
            single_result = analyzer.analyze_comment(review_content)
            print(f"优点: {single_result['advantages']}")
            print(f"缺点: {single_result['disadvantages']}")
            if len(single_result['advantages']) > 0 or len(single_result['disadvantages']) > 0:
                analysis_id = analyzer_db.insert_analysis(
                    review['id'],
                    ','.join(single_result['advantages']),
                    ','.join(single_result['disadvantages'])
                )
                print(f"评论分析结果保存成功，ID: {analysis_id}")
            else:
                print("无有效分析结果")
        except Exception as e:
            print(f"处理评论时发生错误：{e}")
```

## 数据分析
- 运行data_show.py文件，查看数据
-  generate_wordcloud 用于展示评论词云
   ![img_2.png](doc/img_2.png)
-  generate_trend_chart 用于展示价格趋势
    ![img_3.png](doc/img_3.png)
   
> 具体需求还需对代码进行适当的修改。
> 
# 声明
本项目仅供学习交流使用，请勿用于商业用途。一定要限制爬虫请求次数，不要给官方造成不良影响，出现任何问题与作者无关。
