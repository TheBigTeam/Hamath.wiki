**List of steps Django goes through when it wants to load a page:**

1. The requested url is matched in the url.py.

2. The url.py tells django which view.py and which function to call within the view.py.

3. The function in the view.py specifies which HTML page to serve in the browser.


***


### Hamath Django Project Abstracted Layout

***

**Hamath** [main django app]

* SignUp()

* Login()

* Logout()

* About()

* Contact()

**Student** [django app]

* Student()

* GetScore()

* HowToPlay()

**Teacher** [django app]

* Teacher()

* is_teacher()

* AccessDenied()

**Game** [django app]

* PlayGame()

* RookieMode()

* IntermediateMode()

* MasterMode()
