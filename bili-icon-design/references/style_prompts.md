# Style Prompts

Use these fragments inside natural Chinese prompts. Do not paste them as raw keyword lists. Select one primary style unless the user explicitly asks for a hybrid. When a style is selected, use the matching section below as binding visual direction, not as loose inspiration.

## Style Menu

Show this menu after the user chooses an element set:

- 💎 3D玩具风格（高端3D建模渲染 + 真实精致材质）
- 🌸 日系赛璐璐平涂风格（精细原画手绘 + 优雅压感钢笔线稿）
- 🧸 Q版粘土潮玩风格（超轻手工粘土 + 真实手捏指纹肌理）
- 🕹️ 赛博朋克机能风格（酸性科技机能 + 强体积结构）
- 👾 像素游戏风格（16位复古掌机 + 像素完美对齐）
- ✏️ 马克涂鸦风格（不闭合粗重墨线 + 斑驳蜡笔肌理）
- 🎨 韩系单色风格（极简平面单色块 + 粗糙蜡笔磨砂颗粒）
- 🏮 国风水彩风格（纸本重彩淡彩 + 极细手绘炭笔/墨线）
- 🪁 可爱拙拙风格（孔版/丝网印刷肌理 + 斑驳蜡笔粗轮廓）
- ☁️ 充气膨胀风格（多巴胺高饱和配色 + 边缘热合压边线，气球般紧绷张力）

Special requirements:

- 留出文案空间: reserve clear blank space above or below the icon group.
- 专业严肃: reduce cute decorations, use steadier composition and controlled colors.
- 温暖活泼: use warm pink, yellow, orange, and lively small accents.
- 科技未来: use cool blue, cyan, silver, neon accents, and clean futuristic geometry.
- 特定品牌主色: make the provided color the main accent while keeping icon readability.

## Global Defaults

Use a pure white `#FFFFFF` background for every generated image unless the user explicitly changes the skill itself. Do not request off-white paper, gradients, transparent backgrounds, photo scenes, or textured backgrounds.

If the selected style does not explicitly define a palette, use this default color palette in the Chinese prompt: `高饱和配色，色彩对比强烈；马卡龙粉和天蓝色作为主体配色，形成经典的“粉蓝”冷暖对比；奶黄色和白色作为次级点缀对比色，占比约10%，与粉、蓝共同构成经典的Q版三原色搭配，增强画面活力。` If a style section includes its own color requirements or color-related exclusions, the style color requirements take priority.

Every generated prompt must include this exact decoration sentence: `动态点缀元素：图标周围都有细小的二维扁平手绘感装饰（如小星星、闪电、彩带、气泡等），元素尺寸大小不一。` Keep these decorations around each icon, varied in size, flat and hand-drawn, and clearly secondary to the icon subjects.

## 💎 3D玩具风格

Use this Chinese style fragment for 3D玩具风格:

`3D粘土拟态与硅胶潮玩质感。材质为高感抛光的哑光硅胶塑料，带有平滑饱满的圆角和厚度。严格要求图标边缘采用高强度轮廓反光处理，严格要求必须添加冷色青蓝环境反射光映照形成对冲光晕。3D渲染但不是写实，强调玩具级塑料质感、高级商业插画质感、极致精致细节。柔光渲染，Octane render风格，C4D质感。避免AI生成感，避免过度完美对称，避免过度平滑曲线，避免无细节层次堆叠，避免空泛装饰元素，避免泛光噪杂，避免虚幻3D渲染风格。反向词：纯画高光，霓虹强光，发光特效，光亮塑料，亮面硅胶，完美几何图形，CAD制图，3D写实渲染，电脑动画，自动渐变，完美对称。`

## 🌸 日系赛璐璐平涂风格

Use this fixed Chinese style fragment exactly when the user chooses 日系赛璐璐平涂风格:

`日系赛璐璐手绘风（2D Anime Cel-shading Illustration Style），以人工绘制的商业插画为基准，而非AI生成图像风格。严格要求执行图形造型为不对称的二次元手绘，严禁出现严谨直角和完美正圆。线稿为极致干净、具有优雅压感变化与尖锐笔锋的深紫色手绘线，无任何凌乱毛刺。严格要求：每个图标底部必须带有一个扁平、由复古漫画半色调网点（halftone）或斜线排线组成的深色块投影，严禁任何柔和模糊的3D灰度阴影。上色方式为严格分层的赛璐璐平涂结构（cel shading），仅使用1-2层硬边阴影，阴影边界清晰但允许在结构转折处出现轻微柔化过渡。整体避免喷枪、模糊渐变或摄影级光影。严格要求执行局部允许非常轻微的单向色阶变化，用于增强体积但必须保持平面插画感。色彩饱和度高且带通透发光感，呈现粉色到黄色的平滑琉璃渐变与半透明光泽。高光为精心绘制的不规则白色亮面高光块，表现高档玻璃的折射感。画面局部阴影处保留日式漫画网点纸（halftone texture）微弱颗粒肌理。整体严格要求执行画面保留日式漫画网点纸微弱颗粒肌理（halftone texture），但仅在局部阴影区域出现，不覆盖整体画面。必须引入明确的人类手作不完美感：包括轻微线条抖动、局部不完全对称、边缘微小断笔感、印刷偏移感（subtle misalignment），强调人为绘制痕迹优先于视觉完美度，允许轻微不规则与不对称，但必须保持设计可控性与商业插画完成度。`

## 🧸 Q版粘土潮玩风格

Use this fixed Chinese style fragment when the user chooses Q版粘土潮玩风格. Preserve the full fragment, including the negative suffix:

`经典的阿德曼定格动画（Claymation）风格。核心在于保留手工制作的“不完美感”。具有歪扭、非几何学完美的轮廓线与拙朴感的手工不对称性。严格要求材质为粗糙无光的质朴橡皮泥，表面布满真实的指纹按压痕迹、微小的受压凹凸不平、工具划痕与缝隙。所有部件都像是由不同颜色的泥块手工拼接、粘合而成，具有厚重的钝感与非绝对对称性。自然散射光，微弱的深色凹槽物理阴影。高档定格手作美学。--no specular highlights, neon glow, glowing lights, glossy plastic, shiny silicone, perfect geometry, CAD render, 3D CGI animation, vivid colors, smooth rendering`

## 🕹️ 赛博朋克机能风格

Use this Chinese style fragment for 赛博朋克机能风格:

`高档2.5D赛博朋克与酸性科技（acid-tech）手绘游戏原画风格。具有强烈的2.5D立体手绘体积感与高对比度的明暗光影，结构体块转折清晰，分层感十足。严格执行强烈的2.5D立体手绘体积感与清晰的硬表面结构转折。主体体由大面积粉色（pink）涂装板块与银白色/钛金属灰（silver-white/titanium grey）金属装甲极错落有致地拼接而成，纯非单一的全银色或全灰色机身。电光蓝色（electric blue）与黄色（yellow）仅允许作为微小的自发光指示灯、小插头和屏幕等光源点缀，绝不允许作为身体板材大面积出现，占画面比例严格限制在10%左右。整体使用精确明暗对比、硬边高光、局部发光点、体积感机壳与机械细节。反向词：全银色外壳、全灰色外壳、大面积蓝色主体、大面积黄色面板、杂乱机械细节、多余刻线、文字、警告条纹、贴纸、3D写实渲染、油亮光泽、CGI、自动渲染渐变、过密碎块、地面投影。`

## 👾 像素游戏风格

Use this Chinese style fragment for 像素游戏风格:

`经典的16位复古游戏像素画（Pixel Art）道具图标。严格要求造型圆润饱满，呈歪歪扭扭、不对称的手绘像素，严格避开完美正圆与几何直角。使用大颗粒、粗厚厚实的像素块（large chunky pixels）定义轮廓，结构极度简化，坚决杜绝任何无意义的碎碎细节与繁琐结构。黑色粗像素描边，无多余复线，采用平面色块平涂，无任何现代数码光滑渐变。主体阴影单一干净，局部可有少量漂浮的小星星、碎屑和装饰涂鸦。纯白背景，扁平2D。图标底部必须带有一个马克笔组成的浅灰色块投影，严禁任何柔和模糊的3D灰度阴影。反向词：光滑渐变，高分辨率，3D渲染，光泽质感，模糊像素，微小碎屑装饰，完美对称，32位，发光特效，精细拼缝。`

## ✏️ 马克涂鸦风格

Use this Chinese style fragment for 马克涂鸦风格:

`马克笔手绘风（Marker Sketch Style），线条不是电脑矢量图那种光滑、完美的曲线，轮廓线整体采用粗重、有压感变化的实心填充深褐色手写墨线勾边。线稿采用不完全闭合的开放式结构（unclosed lines），在折角和交会处故意断开、留有明显的小手绘缺口（gaps）。严格要求线条在起笔和收笔处呈尖锐笔锋（sharp tapered ends on both ends of the strokes），两端自然收窄呈尖角，带有强烈的毛糙蜡笔质感与手绘抖动感。严格要求执行图形造型圆润饱满、微微歪斜，具有拙朴的手作童趣与非绝对对称，使图标像用马克笔涂块堆叠。扁平平涂，带有微弱的马克笔笔触阴影，极其强调边缘高光的手法：高光为完全不透明、扁平实色的手写蜡笔线条，类似粗头丙烯高光笔的笔画效果，严格要求边缘带有浅蓝色高光噪点，坚决无任何渐变和自然光光晕。扁平2D。反向词：光滑渐变，光泽塑料，真实硅胶，照片级光照，glossy plastic，shiny silicone，perfect geometry，CAD render，3D CGI animation，airbrush gradient，smooth rendering，perfect symmetry。`

## 🎨 韩系单色风格

Use this Chinese style fragment for 韩系单色风格:

`独立画册与手账拼贴风（Zine / Bullet Journal Aesthetic），韩系手帐风格。严格遵守执行图标形体造型极其简化、拙朴，具有微弱的手工扭曲与不对称感（wonky proportions），严格避开任何完美正圆与几何直线，转角圆钝。轮廓线为粗重、两端圆润、边缘带有蜡笔粉尘感的黑色发笔描边，所有线条为手绘抖动线（非直线、非矢量），粗细不均，有强烈压感变化。允许自然断线（局部1-2px断开），但整体结构清晰可识别。配色严格限制只为四种：樱花粉（主色）、炭黑（线稿）、水泥灰（辅助）、柔白（底色）。严格要求不允许有除了这四种其他颜色例如黄色、蓝色。所有颜色为纯色平涂，禁止渐变、阴影、高光、反光与材质渲染。图标造型为手绘简化物体，略微不对称、非几何完美形体，边角圆钝，有轻微“手工绘制误差”。结构为符号化简化设计，但保持清晰识别性。整体比例略偏童趣与随性，不使用精确透视。整体呈现纸张拼贴感与手账排版气质，保持统一视觉系统。画面为纯二维平面构图，无3D，无空间深度、无光影体积关系。反向词：3D渲染，光亮塑料，亮面硅胶，照片级真实，自动渐变映射，柔光层叠义细节，圆形塑料玩具，完美几何体，投影，完美对象，直线，黄色色彩，蓝色色彩。`

## 🏮 国风水彩风格

Use this Chinese style fragment for 国风水彩风格:

`传统中国手绘图标风格（融合轻写意国画 + 手工水彩插画质感 + 轻民俗童趣表达），整体参考真实人工绘制的插画系列，而非数字生成感。图标严格要求图标结构极度简化，轮廓为偏质朴宽厚的手绘线条，避免机械圆滑与僵硬直角。形体造型采用最简单的大号线（Xieyi）与拙朴美学，避开任何完美几何圆与直角。坚决去除任何细碎的内部结构部件，仅用最少、最概括的几何大块面展现外轮廓。形体造型圆润且微弱畸变，无任何完美正圆与几何直角，直角和正圆皆被画成略微歪斜弯曲的手绘线条。轮廓线为中等细、带有一点手画抖动与碳粉沙沙颗粒感的手写炭笔线（charcoal sketch），起笔有提按，收笔呈极细的尖锐笔锋，在线条交接处故意留有明显的断笔缺口（gaps）以产生活气感。上色采用极轻薄的国画淡彩与淡墨平涂叠色，色泽平实温润，伴有极其微弱的纸面水渍痕迹，无任何三维阴影或渐变高光。严格要求古朴典雅的国画矿物配色：朱砂红、黛蓝色、石绿色、藤黄色、纯暗2D，氛围朦胧温润。严格要求在每个图标的底部接触面下方，带有一个扁平、呈横向延伸的手绘淡灰色水墨投影（flat ink-wash ground shadow）。反向词：3D渲染，CG感，过分精细建模，glossy材质，金属高光，neon light，强烈渐变，赛博朋克色彩，电光蓝，荧光粉，矢量UI风格，AI插画感，完美对称，工业设计感，过锐边缘，写实摄影风，Octane render，blender render，塑料质感，复杂细节堆叠，大面积杂乱水渍，多余机械零件。`

## 🪁 可爱拙拙风格

Use this Chinese style fragment for 可爱拙拙风格:

`2D复古孔版印刷与丝网印美学（Risograph & Screenprint）。严格要求执行图形造型为歪扭、不对称的手工剪纸块面，具有刻意的稚气手绘蜡变，严禁出现严谨直角和完美正圆。形体像随意涂鸦画上去的，极其拙朴，严格要求执行图标无任何透视角度。色块直接拼贴，无黑色描边线闭合，仅在局部有极少量的、粗重且带有缺口的黑色油墨线作为点缀。具有歪斜、非几何完美的轮廓线与拙朴稚气的小手绘不对称感。严格要求边缘带有手绘蜡笔的缺口。严格要求色彩为100%纯色专色平涂，无任何光影、无渐变、无高光。严格执行手工印刷套色偏差（色块相互错位叠加，露出底部白纸缝隙，色块内部填充着强烈的沙砾颗粒、丝网印刷半色调噪点，无任何数码渐变。）干净极简的扁平化2D构图。反向词：渐变阴影，3D渲染，光亮质感，霓虹，高光，写实，每个色块都被黑线圈死，完美对齐套色，直线，完美正圆，CAD制图。`

## ☁️ 充气膨胀风格

Use this Chinese style fragment for 充气膨胀风格:

`3D超充气软胶玩具（inflated vinyl toy）风格，严格要求执行图标造型浑厚饱满的有机糖变造型（Chubby, Squishy & Organic Shapes），形体呈高强充气鼓胀感（puffed-up look），略带不规则和不对称，去除了任何工业化的直角与直线，具有强烈的钝感。形体呈现出一种内部充满空气、快要鼓胀裂开的“膨胀感”（Puffy/Bloated look），严格要求执行边缘带有清晰漂亮的热合压边缝线（heat-sealed seams），在关节转折处和压缝周围有着套索的物理挤压褶皱与放射状拉扯线纹（tension wrinkles），表现出气球充满空气的紧绷与张力。材质为哑光泽缎面充气PVC/软胶胶质感（satin-finish vinyl），具有逼真的塑料皮质折痕，排除平滑无褶皱的硬塑料表面。高饱和潮流撞色（Vibrant Pop-Art Contrast Colors）：采用明快、具有高视觉冲击力的波普对比色。干净温暖的工作室漫反射柔光，投影柔和。温暖的工作室漫反射光照。纯白背景。反向词：刚硬形体，平滑无褶皱表面，硬塑料，金属反射，照片级写实，3D写实渲染，矢量描边。`
