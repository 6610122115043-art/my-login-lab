cat > README.md << 'EOF'
# my-login-lab

FastAPI + Argon2id + SQLite registration/login demo.

## Run
    pip install -r requirements.txt
    uvicorn main:app --host 0.0.0.0 --port 8000 --reload
EOF