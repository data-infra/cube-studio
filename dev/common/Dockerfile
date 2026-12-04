# 这是直接使用 官网前端镜像构建新镜像的方法
# docker buildx build --platform linux/amd64 -t ccr.ccs.tencentyun.com/cube-studio/kubeflow-dashboard-frontend:common . --push

FROM ccr.ccs.tencentyun.com/cube-studio/kubeflow-dashboard-frontend:2026.09.01
# 拷入品牌素材
COPY logo.png logo.svg /tmp/brand/

# 容器内换 logo + 改文案。下面的命令与 dev/common/build.sh 的 mac 段一一对应，改规则时改完
# build.sh 直接复制过来，只需机械改三处：dev/common→$LOGO、myapp/static/appbuilder→$APP、sed -i ""→sed -i。
RUN <<'EOF'
LOGO=/tmp/brand
APP=/data/web/static/appbuilder   # 镜像里等价于源码 myapp/static/appbuilder
# ==== 以下与 build.sh 逐行对应 ====
cp $LOGO/logo.png $APP/frontend/cubeStudioLogo.png
cp $LOGO/logo.svg $APP/frontend/static/media/logoCB.*
cp $LOGO/logo.png $APP/assets/favicon.ico

sed -i "s|@CubeStudio| |g" `grep '@CubeStudio' -rl $APP`
sed -i "s|cube-studio.mp4|video/cube-studio-nologo.mp4|g" `grep 'cube-studio.mp4' -rl $APP`
sed -i "s|job-template.mp4|video/job-template-nologo.mp4|g" `grep 'job-template.mp4' -rl $APP`
sed -i "s|CubeStudio|人工智能平台|g" `grep 'CubeStudio' -rl $APP 2>/dev/null || true`
# ==== build.sh 之外：镜像里 /data/web/frontend 是 $APP/frontend 的另一份副本，同步过去 ====
cp -r $APP/frontend/. /data/web/frontend/
rm -rf /tmp/brand
EOF
