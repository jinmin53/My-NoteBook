![](G:\Python+AI笔记\assets\什么是Streamlit.png)

![](G:\Python+AI笔记\assets\Streamlit的基本使用.png)

关于 `Streamlit`组件的详细使用可以去查看 **在线讲义地址**：https://heuqqdmbyk.feishu.cn/wiki/space/7562115166810750995?ccm_open_type=lark_wiki_spaceLink&open_tab_from=wiki_home

```python
# 引入Streamlit模块
import streamlit as st
import pandas as pd

# ==================== 1. 页面配置 ====================
st.set_page_config(page_title="Streamlit入门", page_icon="🎈", layout="wide")

# 设置标题、一级标题和二级标题
st.title("Streamlit入门程序演示")
st.header("一级标题")
st.subheader("二级标题")

# ==================== 2. 文本显示 ====================
st.markdown("**这是Markdown文本**，支持`代码`、*斜体*等格式")
st.write("这是普通文本内容")
st.text("这是纯文本，不会解析格式")
st.caption("这是一段说明性的小字")
st.code("print('Hello World')", language="python")  # 代码块展示

# ==================== 3. 提示信息组件 ====================
st.info("这是一条提示信息")
st.success("操作成功！")
st.warning("这是一个警告")
st.error("这里显示错误信息")

# ==================== 4. 交互输入组件 ====================
# 文本输入
name = st.text_input("请输入姓名", placeholder="点击输入...")
msg = st.text_area("请输入一段文字", height=100)

# 数字输入
number = st.number_input("请输入数字", min_value=0, max_value=100, value=10)

# 选择框
city = st.selectbox("选择城市", ["北京", "上海", "广州", "深圳"])
hobbies = st.multiselect("选择爱好", ["读书", "运动", "音乐", "旅游"])

# 单选框 (通过index指定默认为男)
gender = st.radio("性别", ["男", "女"],index=0)

# 复选框
agree = st.checkbox("我已阅读并同意协议")

# 滑块
age = st.slider("年龄范围", 0, 100, (20, 50))
level = st.slider("难度等级", 1, 10, 5)

# 日期选择
date = st.date_input("选择日期")
time = st.time_input("选择时间")

# 文件上传
uploaded_file = st.file_uploader("上传文件", type=["png", "jpg", "csv"])

# ==================== 5. 按钮 ====================
if st.button("点我"):
    st.write("按钮被点击了！")

# ==================== 6. 布局组件 ====================
# 侧边栏
with st.sidebar:
    st.header("侧边栏设置")
    sidebar_option = st.selectbox("侧边栏选项", ["选项1", "选项2"])

# 分栏布局
col1, col2, col3 = st.columns(3)
with col1:
    st.metric(label="温度", value="25°C", delta="1.2°C")
with col2:
    st.metric(label="湿度", value="60%", delta="-5%")
with col3:
    st.write("第三栏内容")

# 容器与.expander折叠框
with st.container():
    with st.expander("点击查看详细内容"):
        st.write("这是折叠起来的内容")

# 标签页
tab1, tab2 = st.tabs(["标签一", "标签二"])
with tab1:
    st.write("这是标签一的内容")
with tab2:
    st.write("这是标签二的内容")

# ==================== 7. 数据展示 ====================
# 表格
df = pd.DataFrame({
    "姓名": ["张三", "李四", "王五"],
    "年龄": [25, 30, 28],
    "城市": ["北京", "上海", "广州"],
})
st.dataframe(df)  # 可交互表格
st.table(df)  # 静态表格

# 图表
st.line_chart(df, y="年龄")  # 折线图
st.bar_chart(df, y="年龄")  # 柱状图

# ==================== 8. 其他实用组件 ====================
# 进度条
progress_bar = st.progress(0)
for i in range(100):
    progress_bar.progress(i + 1)

# 加载中动画
with st.spinner("正在加载数据..."):
    import time
    time.sleep(2)

# 状态保持（会话状态）
if "count" not in st.session_state:
    st.session_state.count = 0
if st.button("计数器+1"):
    st.session_state.count += 1
st.write(f"当前计数: {st.session_state.count}")
```

