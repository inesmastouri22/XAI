FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY italy_power_xai.ipynb .
RUN mkdir figures

# Run the whole notebook from start to end and print the result as text
CMD ["jupyter", "nbconvert", "--to", "markdown", "--execute", "--stdout", "italy_power_xai.ipynb"]
