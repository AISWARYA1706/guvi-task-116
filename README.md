#population_page.py
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class PopulationPage:
    def _init_(self, driver):
        self.driver = driver
        self.population_xpath = "//div[@id='cp1']//div[contains(@class,'number')]"

    def get_population_count(self):
        """Wait and fetch the population count using XPath"""
        element = WebDriverWait(self.driver, 10).until(
            EC.presence_of_element_located((By.XPATH, self.population_xpath))
        )
        return element.text

        conftest.py
        import pytest
from selenium import webdriver

@pytest.fixture(scope="module")
def setup():
    driver = webdriver.Chrome()
    driver.maximize_window()
    driver.get("https://www.theworldcounts.com/challenges/planet-earth/state-of-the-planet/world-population-clock-live")
    yield driver
    driver.quit()
teat_poppulation_count.py

import time
import pytest
from pages.population_page import PopulationPage

def test_live_population(setup):
    population_page = PopulationPage(setup)

    print("\n Live World Population Count (Press CTRL+C to stop)\n")
    try:
        while True:
            population = population_page.get_population_count()
            print("Current Population:", population)
            time.sleep(2)  # Update every 2 seconds
    except KeyboardInterrupt:
        print("\n Stopped by user.")
    
