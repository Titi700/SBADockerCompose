FROM python:3.12-slim
RUN apt-get update && apt-get install -y git
WORKDIR /sbapp
RUN git clone -b develop --single-branch "https://github.com/mmenapace/SomeBankingApp.git" /sbapp/temp
RUN mkdir /sbapp/SomeBankingApp && mv /sbapp/temp/backend /sbapp/SomeBankingApp/backend
RUN rm -rf /sbapp/temp
WORKDIR /sbapp/SomeBankingApp/backend
RUN pip install -r requirements.txt
EXPOSE 8000
CMD ["uvicorn","main:app","--host","0.0.0.0","--port","8000", "--root-path", "/api"]