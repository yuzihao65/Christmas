照片占位说明
=============

把照片放在这个 photos 文件夹里，文件名与下面一致，页面里的金色虚线占位卡会自动替换成照片：

  gift-01.jpg
  gift-02.jpg
  gift-03.jpg
  gift-04.jpg
  gift-05.jpg

建议尺寸 3:4（例如 900 × 1200 像素），JPG / PNG 都可以（PNG 请自行改 index.html 顶部的 PHOTO_PATHS 扩展名）。

注意：直接双击 index.html 用 file:// 打开时，浏览器禁止把本地图片读成 WebGL 纹理，
卡片会一直保持「照片占位」样式。这是浏览器的安全限制，不是页面出错。

想在本地看到真实照片 / 稳定使用摄像头，请在 圣诞树 文件夹里执行：

  python -m http.server 8000

然后浏览器访问 http://localhost:8000
