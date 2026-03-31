# Sourcemap 反编译指南

## 什么是 Sourcemap

Sourcemap（源码映射文件）是一种将编译/打包后的代码映射回原始源码的文件。通常以 `.map` 为扩展名，包含：

- **sources**: 原始源文件路径列表
- **sourcesContent**: 原始源码内容
- **mappings**: 位置映射关系
- **names**: 变量名映射

## 反编译方法

### 方法 1：手动提取（最简单）

Node.js 脚本直接解析 JSON 并提取源码：

```javascript
const fs = require('fs');
const path = require('path');

// 读取 sourcemap 文件
const map = JSON.parse(fs.readFileSync('cli.js.map', 'utf8'));

// 检查是否包含源码内容
if (!map.sourcesContent) {
  console.log('错误：sourcemap 中没有 sourcesContent');
  process.exit(1);
}

// 提取所有源文件
const outputDir = 'cli-sources';
let count = 0;

map.sources.forEach((sourcePath, i) => {
  const content = map.sourcesContent[i];
  if (!content) return;

  // 清理路径（移除 ../ 前缀）
  let cleanPath = sourcePath.replace(/^\.\.\//, '').replace(/^\.\//, '');

  // 创建输出路径并写入文件
  const outputPath = path.join(outputDir, cleanPath);
  const outputDirPath = path.dirname(outputPath);

  fs.mkdirSync(outputDirPath, { recursive: true });
  fs.writeFileSync(outputPath, content);
  count++;
});

console.log(`已提取 ${count} 个源文件到 ${outputDir} 目录`);
```

运行：
```bash
node extract-sourcemap.js
```

### 方法 2：使用 source-map 库

安装依赖：
```bash
npm install source-map
```

提取源码：
```javascript
const fs = require('fs');
const { SourceMapConsumer } = require('source-map');

const map = JSON.parse(fs.readFileSync('cli.js.map', 'utf8'));

SourceMapConsumer.with(map, null, consumer => {
  consumer.sources.forEach(source => {
    const content = consumer.sourceContentFor(source);
    if (content) {
      console.log(`\n=== ${source} ===\n`);
      console.log(content);
    }
  });
});
```

### 方法 3：在线工具

适合快速查看单个文件：

- [sokra.github.io/source-map-visualization](https://sokra.github.io/source-map-visualization/)
- [source-map.github.io](https://source-map.github.io/)

将 `.map` 文件拖入即可可视化查看。

### 方法 4：使用 source-map-cli

```bash
npx source-map-cli resolve cli.js.map <line> <column>
```

注意：此工具主要用于解析特定位置，不适合批量提取。

## 本次反编译结果

### 执行命令

```bash
cd node_modules/@anthropic-ai/claude-code
node -e "
const fs = require('fs');
const path = require('path');
const map = JSON.parse(fs.readFileSync('cli.js.map', 'utf8'));
const outputDir = 'cli-sources';
map.sources.forEach((sourcePath, i) => {
  const content = map.sourcesContent[i];
  if (!content) return;
  let cleanPath = sourcePath.replace(/^\.\.\//, '').replace(/^\.\//, '');
  const outputPath = path.join(outputDir, cleanPath);
  fs.mkdirSync(path.dirname(outputPath), { recursive: true });
  fs.writeFileSync(outputPath, content);
});
console.log('已提取 ' + map.sources.length + ' 个源文件');
"
```

### 输出目录结构

```
cli-sources/
├── src/                    # 主要源码 (1332 个 .ts 文件)
│   ├── main.tsx           # 主入口 (~804KB)
│   ├── commands/          # CLI 命令处理
│   ├── tools/             # 工具实现
│   ├── hooks/             # React hooks
│   ├── ink/               # 终端 UI 组件库
│   ├── components/        # UI 组件
│   ├── services/          # 服务层
│   ├── utils/             # 工具函数
│   └── ...
├── vendor/                # 第三方原生模块
│   ├── modifiers-napi-src/
│   ├── url-handler-src/
│   ├── audio-capture-src/
│   └── image-processor-src/
└── node_modules/          # 依赖库源码
```

### 统计信息

- 总文件数：4756 个
- TypeScript 源文件：1332 个
- 主入口文件：`src/main.tsx`

## Sourcemap 结构说明

```javascript
{
  "version": 3,              // sourcemap 版本
  "sources": [...],          // 原始文件路径列表
  "sourcesContent": [...],   // 原始文件内容
  "mappings": "...",         // Base64 VLQ 编码的位置映射
  "names": [...],           // 变量名列表
  "file": "cli.js"          // 编译后的文件名
}
```

## 注意事项

1. **并非所有 sourcemap 都包含源码**：有些只包含映射关系，`sourcesContent` 为空数组
2. **路径可能需要清理**：源文件路径常包含 `../` 或 `./` 前缀
3. **文件数量可能很大**：打包项目可能有数千个源文件
4. **仅用于学习研究**：反编译的代码可能受版权保护

## 相关工具

| 工具 | 用途 |
|------|------|
| `source-map` | Node.js 库，解析 sourcemap |
| `source-map-cli` | 命令行工具 |
| `source-map-explorer` | 可视化分析包体积 |
| `sourcemaps.io` | 在线可视化工具 |