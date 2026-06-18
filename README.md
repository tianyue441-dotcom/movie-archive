import streamlit as st
import pandas as pd
import numpy as np

# Page Configuration
st.set_page_config(
    page_title="MovieInside | 영화 데이터 대시보드",
    page_icon="🎬",
    layout="wide",
    initial_sidebar_state="expanded"
)

# Custom CSS for Premium Glassmorphism & Dark Mode Aesthetics
custom_css = """
<style>
    @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&family=Noto+Sans+KR:wght@300;400;500;700&display=swap');

    /* Global Typography */
    html, body, [class*="css"], .stMarkdown {
        font-family: 'Outfit', 'Noto Sans KR', sans-serif;
    }

    /* Main Container Style Override */
    .main {
        background: radial-gradient(circle at 50% 0%, #161b33 0%, #0d0f1a 100%);
        color: #f3f4f6;
    }

    /* Sidebar Custom Styling */
    [data-testid="stSidebar"] {
        background-color: #0b0d16;
        border-right: 1px solid rgba(255, 255, 255, 0.05);
    }

    /* Custom Title Style */
    .title-gradient {
        font-size: 2.5rem;
        font-weight: 800;
        background: linear-gradient(135deg, #a78bfa 0%, #f472b6 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        margin-bottom: 0.5rem;
        letter-spacing: -0.05em;
    }

    /* Glassmorphism Card Style */
    .glass-card {
        background: rgba(255, 255, 255, 0.03);
        border: 1px solid rgba(255, 255, 255, 0.06);
        border-radius: 16px;
        padding: 1.5rem;
        backdrop-filter: blur(12px);
        box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
        transition: transform 0.2s ease, border-color 0.2s ease;
    }
    
    .glass-card:hover {
        transform: translateY(-4px);
        border-color: rgba(167, 139, 250, 0.3);
    }

    /* Box Office No. 1 Spotlight Card styling */
    .spotlight-card {
        background: linear-gradient(135deg, rgba(79, 70, 229, 0.3) 0%, rgba(124, 58, 237, 0.3) 50%, rgba(219, 39, 119, 0.3) 100%);
        border: 1px solid rgba(1
