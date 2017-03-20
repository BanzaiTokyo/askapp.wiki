Here are the major steps that AskApp installation consist of. Each step will be developed and detailed instructions will be added. 

* **Prerequisites** (Linux, Python 3)
* Install **required packages** (Django, requirements.txt, make sure the packages are installed for Python 3)
* **Copy** AskApp files:
git clone git://github.com/BanzaiTokyo/askapp.git <project_name>
* Set up the **database**
* Configure **RECAPTCHA**
* Configure **environment variables**: DJANGO_SECRET, RECAPTCHA_PRIVATE_KEY, RECAPTCHA_PUBLIC_KEY, DB_HOST, DB_DATABASE, DB_USER, DB_PASSWORD, EMAIL_ADDRESS, EMAIL_HOST_PASSWORD, EMAIL_HOST, 
* Make sure that everything is as you want it in **settings.py**: Debug=False, language
* **Prepare Django**: makemigrations, migrate, collectstatic
* Set up **Apache**:  Apache configuration, directory permissions
* **Run** website