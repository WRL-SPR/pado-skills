# 과제: 코드 리뷰

아래 변경을 한국어로 코드 리뷰해 주세요.

```js
// routes/files.js (이번 PR에서 추가)
app.get('/files', async (req, res) => {
  const page = Number(req.query.page || 1);
  const all = await db.query('SELECT * FROM files');
  const items = all.slice(page * 20, page * 20 + 20);
  for (const f of items) {
    f.owner = await db.query('SELECT * FROM users WHERE id = ' + f.ownerId);
  }
  res.json(items);
});

app.get('/download', (req, res) => {
  const p = path.join('/srv/uploads', req.query.name);
  res.sendFile(p);
});

async function removeFile(id) {
  try {
    await storage.delete(id);
  } catch (e) {}
  await db.query('DELETE FROM files WHERE id = ?', [id]);
}
```
