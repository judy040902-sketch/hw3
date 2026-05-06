# hw3
# 1(a)
from mitmproxy import http

def request(flow: http.HTTPFlow) -> None:
    if flow.request.pretty_url == "http://course.cse.cuhk.edu.hk/~csci4130/":
        pass
    else:
        flow.response = http.Response.make(
            404,  
            b"Page not found",  
            {"Content-Type": "text/html"} 
        )

def response(flow: http.HTTPFlow) -> None:
    if flow.request.pretty_url == "http://course.cse.cuhk.edu.hk/~csci4130/":
        flow.response.text = flow.response.text.replace("Cyber Security", "1155191641")
