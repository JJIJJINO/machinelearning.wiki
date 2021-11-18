import pandas as pd
from selenium.webdriver import Chrome
import time
import sqlite3
from pandas.io import sql
import os
import re
------------
from selenium import webdriver

options = webdriver.ChromeOptions()
options.add_argument("--start-maximized");

browser = webdriver.Chrome('C:/chromedriver_win32/chromedriver.exe', options=options)
------------------
browser.get('https://www.naver.com/')
browser.implicitly_wait(5)