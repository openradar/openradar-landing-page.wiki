# Developing Local

Please fork and clone the source repo (supposing you are using linux) and update the submodules:

```bash
$ git clone https://github.com/<your-github-name>/openradar-landing-page.git
$ cd openradar-landing-page
$ git submodule update --init --recursive
```

You'll need a working Python environment with [these packages](https://github.com/openradar/openradar-landing-page/blob/master/requirements.txt) installed. Just run inside your Python environment:

```bash
$ pip install -r requirements.txt
```

Now you can start the development server by issuing:

```bash
$ ./develop_server.sh
```

Open the browser of your linking and direct it to [http://localhost:8000](http://localhost:8000) and you will see the rendered version of the source. You can now edit/add source files and automagically the source will be rendered. Just refresh your browser.

