# 1. Nginx 이미지를 가져옴
FROM nginx:alpine

# 2. npm run build로 만들어진 dist 폴더를 Nginx가 보여줄 폴더로 복사
COPY ./dist /usr/share/nginx/html

# 3. 80번 포트 열기
EXPOSE 80

# 4. Nginx 실행
CMD ["nginx", "-g", "daemon off;"]