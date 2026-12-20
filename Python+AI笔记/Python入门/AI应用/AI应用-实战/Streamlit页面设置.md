```python
import streamlit as st

st.set_page_config(
	# 设置网页标题
    page_title="Ex-stream-ly Cool App",
    # 设置图标icon
    page_icon="🧊",
    # 设置网页整体内容所占范围（centered、wide、None）
    layout="wide",
    # 设置侧边栏
    initial_sidebar_state="expanded",
    menu_items={
        # 当点击Get Help、Report a bug时应当跳转的地址
        'Get Help': 'https://www.extremelycoolapp.com/help',
        'Report a bug': "https://www.extremelycoolapp.com/bug",
        'About': "# This is a header. This is an *extremely* cool app!"
    }
)
```

![](G:\Python+AI笔记\assets\initial_sidebar_state参数.png)