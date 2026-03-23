## Crear proyecto desde terminal

*se abre la carpeta en la que estara el proyecto 

cd /Users/vivismacsito/Desktop/M6\ Django

+ se crea el proyecto minimarket 
vivismacsito@MacBook-Air-de-Viviana M6 Django % mkdir minimarket_project

vivismacsito@MacBook-Air-de-Viviana M6 Django % ls
minimarket_project
vivismacsito@MacBook-Air-de-Viviana M6 Django % cd minimarket_project 

vivismacsito@MacBook-Air-de-Viviana minimarket_project % python3 -m venv venv

vivismacsito@MacBook-Air-de-Viviana minimarket_project % source venv/bin/activate

(venv) vivismacsito@MacBook-Air-de-Viviana minimarket_project % code .
(venv) vivismacsito@MacBook-Air-de-Viviana minimarket_project % pip install django

Successfully installed pip-26.0.1
(venv) vivismacsito@MacBook-Air-de-Viviana minimarket_project % django-admin startproject core .
(venv) vivismacsito@MacBook-Air-de-Viviana minimarket_project % python3 manage.py startapp catalogo
(venv) vivismacsito@MacBook-Air-de-Viviana minimarket_project % 