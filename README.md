# llm-drift-analyze-backend
git clone llm-drift-analyze-backend
cd ~/llm-drift-analyze-backend
source ./venv/bin/activate
uvicorn api:app --host 0.0.0.0 --port 8000 --reload


curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "repos": [
      "https://github.com/lyduchuy1204/erp-aws-terraform-infra"
    ]
  }'