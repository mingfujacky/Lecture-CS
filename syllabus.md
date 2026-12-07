---
marp: true
theme: default
class: default
size: 16:9
paginate: true
header: 國立陽明交通大學 電子與光子學士學位學程
headingDivider: 1
style: |
  section::after {
    content: attr(data-marpit-pagination) '/' attr(data-marpit-pagination-total);
  }
  
  .small-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .small-grid img {
    width: 50%;
  }
  .middle-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .middle-grid img {
    width: 75%;
  }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }
  .grid img {
    width: 100%;
  }
  .red-text {
    color: red;
  }
  
  .blue-text {
    color: blue;  
  }

  .small-text {
    font-size: 0.50rem;
  }
---
# [520003] 計算機概論
##  Introduction to Computer Science (CS)
> 課程講師：林志偉 (jacky.jw.lin@nycu.edu.tw)
> 課程助教：吳長紘 (hitter.wu@gmail.com), 楊羿瑄 (sammyyang1113@gmail.com)
> 上課書籍：計算機概論 v21, 趙坤茂, 張雅惠, 黃俊穎, 黃寶萱, 2026, 全華
> 上課書籍：Computer Science: An Overview v13, J. Glenn Brookshear, 2020, Pearson
> 教材網站：
  - https://github.com/mingfujacky/Lecture-CS.git
  - https://github.com/mingfujacky/Lecture-Python.git
  - https://youtube.com/playlist?list=PLMHSr8fseBzW0p6mg-7qMzb9-U0B1Kd7I&amp;si=bqeSzQ3g6O7B03Lo


# 課程講師 - 林志偉 (Jacky Lin)
> 現職: 陽明交通大學 / 學士後電子與光子學士學位學程 助理教授
> 學歷: 交大資訊管理博士
> 經歷: 台積電資訊科技(IT)
> 專長: 資料工程、程式設計、巨量資料分析

# 課程目標
This course introduces 4 essential parts of Computer Science:
- Hardware (The "Body" of the Computer)
- Python (The "Voice" to Command the Machine)
- Computational Thinking (The "Brain" Behind the Logic)
- Advanced Topics (The "Future" of Computing)

# 授課方式
> 1. 課堂講解
> 2. 課間實作
> 3. 課後作業
> 4. 期中考試
> 5. 期末考試


# 評分方式
- (30%) 課後作業: 6次作業 (不受理遲交)
- (30%) 期中考試
- (40%) 期末考試
> 除「成績計算」或「登錄」有誤外，請同學勿以個人理由請求調整成績

# 期中期末考試試場規定
# 期中期末考試試場規定
> 1. 試場座位：按照座位表安排進入考場入座，不得攜帶書本及參考資料
> 2. 身分證件：攜帶學生證正本或貼有照片之有效身分證件應試，未帶證件者會被要求限期補驗或不得應試。
> 3. 通訊設備：除使用手錶看時間外，手機、平板等3C通訊設備必須放置於指定置物區。若遭監考人員發現使用3C通訊設備，該科扣20分並停止考試。
> 4. 違規處分：嚴禁交談、偷看、抄襲、夾帶或代考。經查獲者，成績以零分計，並依校規處分。
> 5. 入場時間：考試開始30分鐘後，不得進入試場。
> 6. 離場時間：考試開始30分鐘後，始得離開試場。
> 7. 打鐘停筆：考試時間到，應立即停筆，違者將酌予扣分。

# 授課大綱
[115上學期](https://timetable.nycu.edu.tw/?r=main/crsoutline&Acy=115&Sem=1&CrsNo=520003&lang=zh-tw)

# Remark
黃文珍 0958008962