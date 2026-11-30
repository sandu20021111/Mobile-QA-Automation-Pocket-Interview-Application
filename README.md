# 📱Mobile-QA-Automation-Pocket-Interview-Application

A scalable, modular Mobile Test Automation Framework built with **Python**, **Appium**, and **Pytest** following the **Page Object Model (POM)** design pattern. Designed for end-to-end functional and smoke testing of Android applications with automated fixture-based navigation and rich execution reporting.

---

## 🛠️ Tech Stack & Tools

* **Language:** Python 3.x
* **Mobile Automation:** Appium (UiAutomator2)
* **Test Runner:** Pytest (`pytest-order`, `pytest-html`)
* **Design Pattern:** Page Object Model (POM)
* **Reporting:** Allure Report & Pytest-HTML
* **Environment:** Android Studio Emulator / Real Android Device

---

## 📂 Project Structure

```text
MobileQA-AI/
├── ai/                         # AI-assisted test utilities / modules
├── app/                        # Application APK files
├── config/
│   └── config.py               # Desired capabilities & Appium server configuration
├── drivers/                    # Driver initialization helpers
├── pages/                      # Page Object classes (Locators & Page Actions)
│   ├── landing_page.py
│   ├── home_page.py
│   ├── add_question_page.py
│   ├── question_list_page.py
│   └── question_detail_page.py
├── tests/                      # Pytest test suites
│   ├── test_smoke.py
│   ├── test_home.py
│   ├── test_add_question.py
│   └── test_question_flow.py
├── utils/                      # Helper functions & common utilities
├── conftest.py                 # Pytest fixtures (driver setup & pre-test navigation)
└── requirements.txt            # Python dependencies
