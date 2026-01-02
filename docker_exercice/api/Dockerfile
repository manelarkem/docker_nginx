FROM python:3.11
WORKDIR /api
COPY ./requirements.txt .
RUN pip install --no-cache-dir --upgrade -r requirements.txt
COPY app app
COPY run.py run.py
EXPOSE 5000
#CMD ["python3", "-m", "http.server", "8080"]
CMD ["python", "run.py"]