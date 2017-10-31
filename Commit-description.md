This page record some big commit description to explain code changing details.

## [commit-hash-4991878](https://github.com/pmtao/hexo-theme-typography/commit/4991878092c36438ba04fa6fb2179a661238e0b5)

> 本人英文不好，以下部分暂用中文描述。

此次版本提交内容比较多，最新主题效果可以 [参考网站](https://melerpaine.com) ，具体说明如下：

- 增加主题可定制的特性：
  - 支持白色主题和暗黑主题
  - 支持显示分页的**当前页**和**总页数**
  - 支持在主页面和文章页面的标题下方显示**分类、标签**链接
  - 支持生成**分类、标签**的主页面
- 布局模版修改：
  - `footer.jade`: 外部链接中添加 `rel="noopener noreferrer"` 属性，提高链接安全性。[Target="_blank" - the most underestimated vulnerability ever](https://www.jitbit.com/alexblog/256-targetblank---the-most-underestimated-vulnerability-ever/)
  - `head.jade`: 修改 favicon 链接地址；根据主题风格加载 css 文件；注释 `typography-custom-font.css` 链接，消除浏览器报错。
  - `layout.jade`: 样式优化（参见下面说明）
  - `nav.jade`: 网站导航栏增加分类、标签链接；外部链接增加安全参数 `rel="noopener noreferrer"`。
  - `archive.jade`: 归档页增加标题和文章数统计
  - `category-index.jade`: 新增的分类主页模版（为了支持创建分类的主页面，特地创建了一个 npm 包：[hexo-generator-category-enhance](https://www.npmjs.com/package/hexo-generator-category-enhance)，不用像 `Next` 主题必须通过 `hexo` 命令创建一个页面的方式来实现。）
  - `category.jade`: 在某个分类的页面中增加标题和翻页链接
  - `tag-index.jade`: 新增的标签主页模版
  - `tag.jade`: 在某个标签的页面中增加标题和翻页链接
  - `post.jade`: 在文章底部的上下翻页链接后添加相应的文章标题
  - `mixins.jade`: 
    - `make_post`: 在主页面和文章页面的标题下方显示**分类、标签**链接
    - `make_pager`: 根据主题设置，在翻页链接上方显示当前页数和总页数。将`上一页`前的箭头图标向右改为向左。
    - `tagList`: 增加标签列表展示方法
    - `categoryList`: 增加分类列表展示方法
- 样式错误修正(`style.scss` `style-dark.scss`)：
  - 原问题：PC 浏览器的宽度正好为 768px，或者使用 9.7 寸 iPad 竖屏浏览时(宽度相当于 768px)，此时页面的页脚版权部分（© 2017 这几行），会和大标题一起显示在页面顶部，修正为单独显示在页面底部，与宽度小于768px时一致。
- 样式优化(`style.scss` `style-dark.scss` `typography.js`)：
  - 页面加载过渡动画微调：动画时间由 0.5s 改为 0.3s。
  - 在 PC浏览器上，当页面高度过低时，大标题和导航链接将重叠，优化为：高度低于 600px时，大标题和导航链接移至页面顶部居中，页脚版权信息放在页面底部。
- 语言文件中添加主题新增的配置项名称
- 添加字体文件 `fontawesome-webfont.woff2`，消除浏览器报错。
- README.md 中增加主题新增的特性和使用说明
- 增加 git 忽略文件定义：.gitignore
- 修改 package.json 定义的执行脚本 `npm run scss-compile`：增加暗黑主题文件编译。