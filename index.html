<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
<title>我的美食相册</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:system-ui,-apple-system,'Segoe UI',Roboto,sans-serif; }
  body { background:#fbf8f3; min-height:100vh; display:flex; flex-direction:column; align-items:center; padding:16px 12px 40px; }
  .app-container { width:100%; max-width:1200px; background:#fff; border-radius:28px; box-shadow:0 8px 28px rgba(0,0,0,.04); padding:24px 20px 32px; }
  @media (max-width:480px){ .app-container{ padding:16px 12px 24px; border-radius:20px; } }
  .header { text-align:center; margin-bottom:28px; padding-bottom:12px; border-bottom:1px solid #f0eae2; }
  .header h1 { font-size:1.9rem; font-weight:400; color:#3e3a36; margin-bottom:6px; }
  .header .subhead { font-size:1rem; color:#a0988c; font-weight:300; }
  @media (max-width:480px){ .header h1{ font-size:1.6rem; } }
  .upload-section { background:#faf7f2; border-radius:24px; padding:24px 20px; margin-bottom:32px; border:1px dashed #d9cfc0; }
  .upload-label { display:flex; flex-direction:column; align-items:center; cursor:pointer; gap:8px; }
  .upload-icon { font-size:2.8rem; opacity:.7; }
  .upload-text { font-size:1.1rem; color:#6b6258; }
  .upload-hint { font-size:.85rem; color:#b4aa9e; margin-top:4px; }
  #fileInput { display:none; }
  .gallery-title { font-size:1.3rem; font-weight:400; color:#4d463e; margin:16px 0 12px 6px; display:flex; justify-content:space-between; align-items:center; }
  .gallery-title span { font-size:.9rem; color:#b7ada1; background:#f3efe9; padding:4px 12px; border-radius:30px; }
  .photo-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(160px,1fr)); gap:14px; margin-top:8px; }
  @media (max-width:480px){ .photo-grid{ grid-template-columns:repeat(auto-fill,minmax(130px,1fr)); gap:10px; } }
  .photo-card { position:relative; aspect-ratio:1/1; border-radius:20px; overflow:hidden; background:#f5f0e9; box-shadow:0 4px 12px rgba(0,0,0,.02); cursor:pointer; border:1px solid #efe8df; transition:transform .15s; }
  .photo-card:hover { transform:translateY(-3px); }
  .photo-card img { width:100%; height:100%; object-fit:cover; display:block; }
  .delete-btn { position:absolute; top:6px; right:6px; width:30px; height:30px; border-radius:30px; background:rgba(255,255,255,.85); border:none; color:#867b6f; font-size:16px; display:flex; align-items:center; justify-content:center; cursor:pointer; opacity:.6; }
  .delete-btn:hover { opacity:1; color:#c17b5e; }
  @media (max-width:480px){ .delete-btn{ width:34px; height:34px; font-size:18px; opacity:.7; } }
  .no-photos { grid-column:1/-1; text-align:center; padding:56px 16px; background:#fcfaf7; border-radius:28px; color:#b8aea2; font-size:1.1rem; border:1px solid #efe9e1; }
  .footer-note { margin-top:28px; text-align:center; font-size:.8rem; color:#cfc6bc; }
  .modal { display:none; position:fixed; inset:0; background:rgba(30,25,20,.9); align-items:center; justify-content:center; z-index:1000; padding:16px; flex-direction:column; }
  .modal.active { display:flex; }
  .modal-img { max-width:92vw; max-height:80vh; border-radius:24px; object-fit:contain; }
  .modal-close { margin-top:20px; background:rgba(255,255,255,.9); border:none; color:#4a3f38; font-size:1rem; padding:12px 32px; border-radius:40px; cursor:pointer; }
  .loading { text-align:center; padding:40px; color:#b8aea2; grid-column:1/-1; }
</style>
</head>
<body>
<div class="app-container">
  <div class="header">
    <h1>🍲 我的美食相册</h1>
    <div class="subhead">亲手做的味道 · 多设备同步</div>
  </div>

  <div class="upload-section" id="uploadSection">
    <label for="fileInput" class="upload-label">
      <span class="upload-icon">📸</span>
      <span class="upload-text">点击上传美食照片</span>
      <span class="upload-hint">支持 JPG / PNG / WEBP · 可多选 · 自动同步</span>
    </label>
    <input type="file" id="fileInput" accept="image/*" multiple>
  </div>

  <div class="gallery-title">
    我的作品
    <span id="photoCount">加载中...</span>
  </div>

  <div class="photo-grid" id="photoGrid">
    <div class="loading">⏳ 正在加载照片...</div>
  </div>

  <div class="footer-note">云端同步 · 手机电脑都能看</div>
</div>

<div class="modal" id="imageModal">
  <img class="modal-img" id="modalImage" src="" alt="美食大图">
  <button class="modal-close" id="closeModalBtn">关闭</button>
</div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
// ============ 已填好的配置 ============
const SUPABASE_URL = 'https://xxqpgbpdkeaiijgomqnx.supabase.co';
const SUPABASE_ANON_KEY = 'sb_publishable_KQEyVG2Xo_pVMAhoBc6VYg_u0-_wvhS';
// ======================================

const { createClient } = supabase;
const sb = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

const BUCKET = 'food-photos';
const TABLE = 'photos';

const photoGrid = document.getElementById('photoGrid');
const photoCountSpan = document.getElementById('photoCount');
const fileInput = document.getElementById('fileInput');
const modal = document.getElementById('imageModal');
const modalImage = document.getElementById('modalImage');
const closeModalBtn = document.getElementById('closeModalBtn');
const uploadSection = document.getElementById('uploadSection');

function getPublicUrl(path) {
  const { data } = sb.storage.from(BUCKET).getPublicUrl(path);
  return data.publicUrl;
}

async function loadPhotos() {
  photoGrid.innerHTML = '<div class="loading">⏳ 正在加载照片...</div>';

  const { data, error } = await sb
    .from(TABLE)
    .select('*')
    .order('created_at', { ascending: false });

  if (error) {
    console.error('加载失败:', error);
    photoGrid.innerHTML = '<div class="no-photos">加载失败，请检查表和权限</div>';
    photoCountSpan.textContent = '0 张';
    return;
  }

  renderPhotos(data || []);
}

function renderPhotos(photos) {
  photoGrid.innerHTML = '';
  photoCountSpan.textContent = `${photos.length} 张`;

  if (photos.length === 0) {
    photoGrid.innerHTML = '<div class="no-photos">🍽️ 还没有照片，上传第一张美食吧</div>';
    return;
  }

  photos.forEach(photo => {
    const url = getPublicUrl(photo.path);
    const card = document.createElement('div');
    card.className = 'photo-card';

    const img = document.createElement('img');
    img.src = url;
    img.alt = photo.name || '美食';
    img.loading = 'lazy';

    const deleteBtn = document.createElement('button');
    deleteBtn.className = 'delete-btn';
    deleteBtn.textContent = '✕';

    card.addEventListener('click', (e) => {
      if (e.target === deleteBtn) return;
      modalImage.src = url;
      modal.classList.add('active');
    });

    deleteBtn.addEventListener('click', async (e) => {
      e.stopPropagation();
      if (!confirm('确定删除这张照片？')) return;

      const { error: storageErr } = await sb.storage.from(BUCKET).remove([photo.path]);
      if (storageErr) { alert('删除文件失败: ' + storageErr.message); return; }

      const { error: dbErr } = await sb.from(TABLE).delete().eq('id', photo.id);
      if (dbErr) { alert('删除记录失败: ' + dbErr.message); return; }

      loadPhotos();
    });

    card.appendChild(img);
    card.appendChild(deleteBtn);
    photoGrid.appendChild(card);
  });
}

async function uploadFiles(files) {
  const imageFiles = Array.from(files).filter(f => f.type.startsWith('image/'));
  if (imageFiles.length === 0) { alert('请选择图片文件'); return; }

  photoCountSpan.textContent = '上传中...';

  for (const file of imageFiles) {
    const ext = file.name.split('.').pop();
    const path = `${Date.now()}_${Math.random().toString(36).slice(2,8)}.${ext}`;

    const { error: uploadErr } = await sb.storage
      .from(BUCKET)
      .upload(path, file, { cacheControl: '3600', upsert: false });

    if (uploadErr) {
      console.error('上传失败:', uploadErr, file.name);
      continue;
    }

    const { error: dbErr } = await sb.from(TABLE).insert({
      name: file.name,
      path: path
    });

    if (dbErr) {
      console.error('写入记录失败:', dbErr);
      await sb.storage.from(BUCKET).remove([path]);
    }
  }

  fileInput.value = '';
  loadPhotos();
}

fileInput.addEventListener('change', (e) => uploadFiles(e.target.files));

uploadSection.addEventListener('click', (e) => {
  if (e.target.tagName !== 'LABEL' && !e.target.closest('label')) {
    fileInput.click();
  }
});

uploadSection.addEventListener('dragover', (e) => {
  e.preventDefault();
  uploadSection.style.background = '#f2ede5';
});
uploadSection.addEventListener('dragleave', () => {
  uploadSection.style.background = '#faf7f2';
});
uploadSection.addEventListener('drop', (e) => {
  e.preventDefault();
  uploadSection.style.background = '#faf7f2';
  if (e.dataTransfer.files.length > 0) uploadFiles(e.dataTransfer.files);
});

closeModalBtn.addEventListener('click', () => {
  modal.classList.remove('active');
  modalImage.src = '';
});
modal.addEventListener('click', (e) => {
  if (e.target === modal) { modal.classList.remove('active'); modalImage.src = ''; }
});
window.addEventListener('keydown', (e) => {
  if (e.key === 'Escape' && modal.classList.contains('active')) {
    modal.classList.remove('active'); modalImage.src = '';
  }
});

loadPhotos();
</script>
</body>
</html>
