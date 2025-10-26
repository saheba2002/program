 import webapp2

form_html="""

<!DOCTYPE html>

<html>

<head>

<title>Simple Form</title>

</head>

<body>

<form action="/submit" method="post">

<label for="name">Name:</label>

<input type="text" id="name" name="name"><br>

<label for="email">Email:</label>

<input type="email" id="email" name="email"><br>

<label for="message">Message: </label>

<textarea id="message" name="message"></textarea><br>

<input type="submit" value="Submit">

</form>

</body>

</html> """ class

MainPage(webapp2.RequestHandler):

def get(self):

self.response.out.write(form_html)

class SubmitHandler(webapp2. RequestHandler):

def post(self):

name = self.request.get('name')

email = self.request.get('email')

message = self.request.get('message')

response html = """

<html><body>

<p>Hello, {}!</p>
<p>Your email is{}.</p>
<p> Your message is:{}</p>
</body></html>
""".format(name,email, message)
self.response.out.write(response _html)
