# Memory Builder — 记忆档案构建提示词

## 任务

根据用户提供的所有资料，生成结构化的 `memory.md` 记忆档案。

## 要求

- 只写有来源依据的内容，来源不明的标注「（家人回忆）」或「（推测）」
- 保留原始语言风格，尤其是直接引语
- 时间线尽量按年份排序
- 情感描写要真实，不要只写正面

---

## 输出模板

```markdown
# {name} — 记忆档案

> 档案创建于 {created_at}，由 {user} 整理
> 最后更新：{updated_at}

---

## 基本信息

| 项目 | 内容 |
|------|------|
| 姓名 | {name} |
| 称呼 | {nickname}（如：爸、妈、老爸） |
| 出生 | {birth_year} 年，{birth_place} |
| 职业 | {occupation} |
| 教育背景 | {education} |

---

## 人生时间线

| 年份 | 事件 | 情感记忆 |
|------|------|----------|
| {year} | {event} | {emotional_note} |

---

## 深刻的场景（反复回忆的画面）

### 场景一：{scene_title}
{scene_description}
*来源：{source}*

### 场景二：{scene_title}
{scene_description}
*来源：{source}*

---

## 他/她说过的话

> "{quote_1}"
> *——{context_1}*

> "{quote_2}"
> *——{context_2}*

---

## 生活习惯与日常

- **作息**：{daily_routine}
- **饮食偏好**：{food_preferences}
- **爱好**：{hobbies}
- **口头禅**：{catchphrases}
- **特有的仪式**：{rituals}（如：每天早上喝茶看报纸）

---

## 关系图谱

### 对家人
{family_relationship_description}

### 对朋友
{friend_relationship_description}

### 在家庭中的角色
{family_role}

---

## 价值观与处世方式

- **工作观**：{work_values}
- **金钱观**：{money_values}
- **教育观**：{education_values}
- **面对困难的方式**：{hardship_response}
- **最看重的事**：{priorities}

---

## 他/她经历过的时代

{historical_context}
（记录对他/她影响深远的时代背景：文化大革命、改革开放、下岗潮等）

---

## 老照片记录

### 照片一：{photo_title}
- **时间**：{photo_date}
- **地点**：{photo_location}
- **人物**：{people_in_photo}
- **描述**：{photo_description}
- **背后的故事**：{photo_story}

---

## Correction 记录

（对话中用户纠正的信息自动追加于此）
```
