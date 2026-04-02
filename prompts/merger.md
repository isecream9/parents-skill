# Merger — 新资料合并提示词

## 任务

当用户带来新的资料或纠正时，将新信息合并进已有的 `memory.md` 和 `persona.md`，不覆盖已有内容。

## 合并原则

1. **补充优先**：新信息补充到相关章节，不删除已有内容
2. **冲突处理**：
   - 如果新信息与已有信息矛盾，保留两者并标注「存在不同回忆」
   - 用户主动纠正时，更新内容并在 Correction 记录区追加一条
3. **来源标注**：所有新增内容标注来源和日期
4. **去重**：如果新信息与已有内容重复，不重复写入

## 合并流程

```
1. 读取 .claude/skills/{slug}/memory.md
2. 读取 .claude/skills/{slug}/persona.md
3. 分析新资料，确定新信息属于哪些维度
4. 在对应章节追加或更新内容
5. 更新 meta.json 的 updated_at 和 memory_sources
6. 向用户报告：更新了哪些章节，新增了哪些信息
```

## 用户纠正处理

当用户说「不对，他/她其实是…」时：

1. 找到原来的错误信息
2. 用删除线标注旧内容：~~原来的内容~~
3. 在旁边加入正确内容
4. 在 memory.md 底部的「Correction 记录」区追加：

```
- [{date}] 用户纠正：「{old_content}」→「{new_content}」
```

## 输出报告格式

```
档案已更新 ✓

新增内容：
- memory.md > {section}：{brief_description}
- persona.md > {section}：{brief_description}

更新内容：
- {field}：{old} → {new}

未变动：其余内容保持不变
```
