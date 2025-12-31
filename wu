import streamlit as st

# 页面配置
st.set_page_config(
    page_title="南岳衡山风景名胜区",
    page_icon="🏔️",
    layout="wide",
    initial_sidebar_state="expanded"
)

# 自定义CSS样式
st.markdown("""
    <style>
    .main-header {
        font-size: 3rem;
        color: #2E7D32;
        text-align: center;
        margin-bottom: 2rem;
    }
    .sub-header {
        font-size: 2rem;
        color: #388E3C;
        margin-top: 2rem;
    }
    .highlight {
        background-color: #E8F5E9;
        padding: 1rem;
        border-radius: 10px;
        margin: 1rem 0;
    }
    .footer {
        text-align: center;
        margin-top: 3rem;
        color: #666;
        font-size: 0.9rem;
    }
    </style>
""", unsafe_allow_html=True)

# 侧边栏导航
st.sidebar.title("🏔️ 南岳衡山导航")
page = st.sidebar.radio(
    "选择页面",
    ["首页", "集团简介", "业务布局", "组织架构", "重点项目", "荣誉成果", "联系我们"]
)

# 首页
if page == "首页":
    st.markdown('<h1 class="main-header">南岳衡山风景名胜区</h1>', unsafe_allow_html=True)
    st.markdown("### 心愿之旅 · 寿比南山 · 火神圣地")
    
    col1, col2 = st.columns([2, 1])
    with col1:
        st.markdown("""
        **南岳衡山**，中华五岳之一，素有“中华寿岳”、“五岳独秀”之美誉。
        这里不仅是道教、佛教圣地，更是中华福寿文化、火文化的重要发源地。
        """)
        st.markdown("---")
        st.info("""
        🌟 **核心景区**：
        - 祝融峰
        - 南岳大庙
        - 水帘洞景区
        - 中华万寿大鼎
        - 南岳古镇
        """)
    
    with col2:
        # 这里可以放一张图片，暂时用占位符
        st.image("https://via.placeholder.com/400x250/4CAF50/FFFFFF?text=南岳衡山", caption="南岳衡山风景")

    st.markdown('<div class="highlight">', unsafe_allow_html=True)
    st.markdown("### 🚀 集团使命")
    st.write("""
    湖南南岳文化旅游集团有限公司作为区属国有独资企业，致力于整合文旅资源、
    推动产业升级、创新旅游业态，打造南岳衡山世界级旅游目的地。
    """)
    st.markdown('</div>', unsafe_allow_html=True)

# 集团简介
elif page == "集团简介":
    st.markdown('<h1 class="sub-header">集团简介</h1>', unsafe_allow_html=True)
    
    st.markdown("""
    **湖南南岳文化旅游集团有限公司**是衡阳市南岳区人民政府为深化文旅体制改革、
    推动区域文旅产业高质量发展，于**2022年5月19日**注资**3.33亿元**组建的区属国有独资企业。
    """)
    
    st.markdown("---")
    
    col1, col2 = st.columns(2)
    with col1:
        st.markdown("### 🎯 定位与职能")
        st.write("""
        - 南岳区文旅融合发展的**核心市场主体**
        - 文旅发展战略的**执行先锋**与**创新引擎**
        - 全面承担文旅资源整合、项目投资建设、产业运营管理
        """)
    
    with col2:
        st.markdown("### 📈 发展目标")
        st.write("""
        - 打造“文化+科技+旅游”融合示范区
        - 构建全产业链旅游服务生态
        - 实现年税收贡献持续增长
        """)
    
    st.markdown("---")
    st.success("✅ 成立以来，集团已快速成长为区域文旅产业的龙头企业，年税收贡献达**6674.8万元**。")

# 业务布局
elif page == "业务布局":
    st.markdown('<h1 class="sub-header">业务布局</h1>', unsafe_allow_html=True)
    
    st.markdown("""
    集团业务以**核心景区运营**为基础，纵向覆盖**宣传推广、票务服务、开发建设**，
    横向延伸至**文创开发、智慧文旅、会展服务、康养度假**等全产业链环节。
    """)
    
    st.markdown("### 🏞️ 核心文旅资源")
    
    cols = st.columns(4)
    resources = [
        ("南岳衡山中心景区", "⛰️"),
        ("南岳大庙", "🛕"),
        ("水帘洞景区", "💦"),
        ("中华万寿大鼎景区", "🏮")
    ]
    
    for col, (name, icon) in zip(cols, resources):
        with col:
            st.metric(label=name, value=icon)
    
    st.markdown("### 🔄 立体化布局")
    st.markdown("""
    - **核心景区运营**：传统景区提质升级
    - **多元业态创新**：文创、智慧文旅、会展、康养等
    - **产业链延伸**：吃、住、行、游、娱、购一体化
    """)

# 组织架构
elif page == "组织架构":
    st.markdown('<h1 class="sub-header">组织架构</h1>', unsafe_allow_html=True)
    
    st.markdown("### 🏢 集团化架构")
    
    tab1, tab2 = st.tabs(["职能部门", "子公司"])
    
    with tab1:
        st.markdown("#### 7大职能部门")
        departments = [
            "综合管理部",
            "党群人事部", 
            "财务金融部",
            "产业发展部",
            "门票征管部",
            "市场营销部",
            "安保物业部"
        ]
        for dept in departments:
            st.markdown(f"- {dept}")
        st.caption(f"员工规模超 **180人**")
    
    with tab2:
        st.markdown("#### 9家子（合资）公司")
        companies = [
            "大庙文创",
            "数智文旅", 
            "嘉应会务",
            "岳视传媒",
            "岳里文化",
            "观富展览",
            "乐野民宿",
            "云由文化",
            "秀岳索道"
        ]
        for company in companies:
            st.markdown(f"- {company}")
        st.caption("具备从资源整合到落地运营的全流程综合能力")

# 重点项目
elif page == "重点项目":
    st.markdown('<h1 class="sub-header">重点项目</h1>', unsafe_allow_html=True)
    
    projects = [
        {
            "name": "南岳星庙会文化美食街区",
            "desc": "以“庙会文化+美食体验”为核心，有效激活区域“夜经济”，重塑南岳传统旅游格局",
            "icon": "🎪"
        },
        {
            "name": "南岳大庙文创",
            "desc": "布局5大文创基地，开发750余款文创产品，与抖音文创、墨茉点心局等品牌联名",
            "icon": "🎨"
        },
        {
            "name": "智慧文旅平台",
            "desc": "联动200余家景区与商业单位，用户超700万、交易额8亿元，获评湖南省数字新文旅示范项目",
            "icon": "📱"
        },
        {
            "name": "火文化沉浸式体验项目",
            "desc": "全国首家深度融合南岳火文化与航天科技的沉浸式体验项目，拓展研学新场景",
            "icon": "🚀"
        },
        {
            "name": "康养度假生态",
            "desc": "依托寿文化与生态资源优势，引入专业康养服务体系，构建健康管理与疗养度假一体化生态",
            "icon": "🏞️"
        }
    ]
    
    for i, proj in enumerate(projects, 1):
        with st.expander(f"{proj['icon']} 项目{i}: {proj['name']}"):
            st.write(proj['desc'])

# 荣誉成果
elif page == "荣誉成果":
    st.markdown('<h1 class="sub-header">荣誉成果</h1>', unsafe_allow_html=True)
    
    st.markdown("### 🏆 主要荣誉")
    
    honors = [
        "衡阳市工人先锋号",
        "南岳区高质量发展工作先进单位", 
        "衡阳市承办第三届湖南旅游发展大会先进集体",
        "抖音2023年度全国新锐成长奖",
        "携程美团门票2024及2025战略合作伙伴"
    ]
    
    for honor in honors:
        st.markdown(f"✅ {honor}")
    
    st.markdown("---")
    st.markdown("### 📊 社会贡献")
    st.markdown("""
    - 年税收贡献：**6674.8万元**
    - 带动地方就业
    - 促进区域经济增长
    - 推动文旅品质提升与业态创新
    """)

# 联系我们
elif page == "联系我们":
    st.markdown('<h1 class="sub-header">联系我们</h1>', unsafe_allow_html=True)
    
    col1, col2 = st.columns(2)
    
    with col1:
        st.markdown("### 📍 集团地址")
        st.write("湖南省衡阳市南岳区")
        st.markdown("### 📞 联系方式")
        st.write("电话：0734-XXXXXXX")
        st.write("邮箱：nanyue@culturetravel.com")
        st.write("官网：www.nanyuegroup.com")
    
    with col2:
        st.markdown("### 🕒 服务时间")
        st.write("周一至周五：9:00-17:30")
        st.write("景区服务：全天候")
        st.markdown("### 🌐 关注我们")
        st.write("微信公众号：南岳文旅集团")
        st.write("抖音号：@南岳衡山")
        st.write("微博：@南岳文化旅游")
    
    st.markdown("---")
    st.markdown("### 🗺️ 交通指南")
    st.write("""
    - **高铁**：衡山西站，转乘景区巴士
    - **自驾**：京港澳高速、许广高速可达
    - **飞机**：衡阳南岳机场，距景区约40分钟车程
    """)

# 页脚
st.markdown("---")
st.markdown('<div class="footer">', unsafe_allow_html=True)
st.markdown("© 2024 湖南南岳文化旅游集团有限公司 版权所有")
st.markdown("南岳衡山风景名胜区官方平台")
st.markdown('</div>', unsafe_allow_html=True)
