<!-- 
aml_guardbot_project/
│
├── app.py
├── run_eval.py
├── test_queries.py
├── streamlit_aml.py
├── requirements.txt
├── evaluation_report.csv
├── evaluation_report.md
├── README.md
└── .gitignore 
-->

python3 -m venv venv
source venv/bin/activate

<!-- update api key in .env file -->

pip3 install -r requirements.txt

streamlit run stremlit_demo.py

<!-- Update the user prompts in test_queries.py if required -->

python3 run_eval.py
