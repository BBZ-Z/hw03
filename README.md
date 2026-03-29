# hw03
人脸识别系统
项目结构
采用 Streamlit 实现轻量级 Web 界面
使用 face_recognition（基于 dlib）完成人脸检测、特征提取与比对
人脸库采用文件夹分类存储，程序自动加载构建特征库
功能说明
人脸检测：定位图片中所有人脸位置并框选
人脸识别：提取人脸 128 维特征，与已知库计算距离完成匹配
界面流程：上传图片 → 自动处理 → 展示带框 + 姓名的结果图
人脸库准备
在项目 images/ 目录下，以真实姓名创建子文件夹，放入对应人脸照片即可，程序自动加载。
运行方式
安装依赖：pip install streamlit face_recognition
运行：streamlit run app.py

  Local URL: http://localhost:8501
  Network URL: http://10.132.95.137:8501