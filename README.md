# Wave Interference VR

这是一个可直接部署到 GitHub Pages 的 WebXR/Three.js 单文件课堂演示。`index.html` 是唯一运行入口，里面已经内置 Three.js、场景逻辑、粒子场、VR 控制面板和桌面 HUD，不需要 CDN、图片、模型或本地 `file://` 资源。

## 本地预览

不要用 `file://` 作为最终测试方式。请在这个目录里启动一个本地服务器：

```bash
cd wave-interference-vr
python3 -m http.server 8080
```

然后在电脑浏览器打开：

```text
http://localhost:8080/
```

本地 `localhost` 可以用于普通 3D 预览和部分 WebXR 能力检测；Meta Quest 真机测试建议使用 GitHub Pages 的 HTTPS 地址。

## 上传到 GitHub 仓库

1. 在 GitHub 创建一个新仓库，例如 `wave-interference-vr`。
2. 把本目录里的三个文件上传到仓库根目录：
   - `index.html`
   - `README.md`
   - `test-checklist.md`
3. 如果用命令行，可以在 `wave-interference-vr` 目录内执行：

```bash
git init
git add index.html README.md test-checklist.md
git commit -m "Initial WebXR wave interference demo"
git branch -M main
git remote add origin https://github.com/<your-name>/<repo-name>.git
git push -u origin main
```

## 开启 GitHub Pages

1. 打开仓库页面。
2. 进入 `Settings` -> `Pages`。
3. `Source` 选择 `Deploy from a branch`。
4. `Branch` 选择 `main`，目录选择 `/root`。
5. 点击 `Save`。
6. 等待 Pages 构建完成，然后打开：

```text
https://<your-name>.github.io/<repo-name>/
```

WebXR 需要安全上下文。GitHub Pages 的 `https://` 地址符合这个要求。

## 用 Meta Quest Browser 打开

1. 戴上 Quest 头显并连接网络。
2. 打开 `Meta Quest Browser`。
3. 输入 GitHub Pages 地址：`https://<your-name>.github.io/<repo-name>/`。
4. 页面加载后先确认普通 3D 预览可见。
5. 点击右上控制面板里的 `ENTER VR`。
6. 允许浏览器进入沉浸式 VR。
7. 进入 VR 后，2D HUD 会隐藏，场景内会出现浮动控制面板；用控制器射线指向按钮，按钮高亮后扣动扳机触发。

## VR 内控制

VR 控制面板包含：

- 同相 / 反相
- 暂停 / 继续
- 振幅 + / 振幅 -
- 波长 + / 波长 -
- 源距 + / 源距 -
- 显示 / 隐藏节点线
- 显示 / 隐藏场网格
- Demo Mode
- 低性能 / 高画质

两个振源也可以用 Quest 控制器射线抓取拖动。桌面浏览器中可以用鼠标或触控板拖动振源，并用 OrbitControls 旋转查看。

## Demo Mode

点击 `Demo` 或 VR 面板里的 `Demo Mode` 后，会按 5 步自动演示，每步约 8 秒：

1. 同相：显示中央增强区域。
2. 反相：显示中央抵消/节点。
3. 改变源距：展示节点线间距变化。
4. 改变波长：展示干涉条纹变化。
5. 冻结波前：停下来方便讲解。

再次点击 `退出` 或手动改参数会退出 Demo Mode。

## 性能建议

- 默认高画质粒子场约 12k 粒子，适合电脑预览、投影和性能较好的 Quest。
- `低性能` 模式约 5k 粒子，并降低像素比，推荐 Quest 2 或出现卡顿时使用。
- 场景避免每帧创建几何体、材质和纹理；节点线和射线检测会复用缓冲区。
- 透明粒子已经控制在一个粒子层，避免过多透明材质叠加。

## 状态提示排查

- `ENTER VR`：当前页面检测到可请求 `immersive-vr`，点击即可进入 VR。
- `WEBXR NEEDS HTTPS`：当前不是可用的 HTTPS/localhost 安全环境。请使用 GitHub Pages 的 `https://` 地址，不要用 `file://` 或普通局域网 `http://` 作为最终测试。
- `WEBXR NOT AVAILABLE`：当前浏览器没有 `navigator.xr`，或 WebXR 被浏览器阻止。请使用 Meta Quest Browser、更新浏览器和 Quest 系统，并确认页面是 HTTPS。
- `VR NOT SUPPORTED`：浏览器存在 WebXR，但这个设备/浏览器不支持 `immersive-vr`。请在 Quest 头显里的 Meta Quest Browser 中测试。

参考资料：

- MDN WebXR Device API: https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API
- MDN `isSessionSupported`: https://developer.mozilla.org/en-US/docs/Web/API/XRSystem/isSessionSupported
- Three.js VR content guide: https://threejs.org/docs/#manual/en/introduction/How-to-create-VR-content
- Three.js `VRButton`: https://github.com/mrdoob/three.js/blob/dev/examples/jsm/webxr/VRButton.js

## 维护说明

当前部署版为了 GitHub Pages 最快可用，把代码打包成单个 `index.html`。这对部署最稳，但不适合长期手写维护。后续继续迭代时，建议维护源码目录，再打包生成部署文件，不要直接改压缩后的 `index.html`。
