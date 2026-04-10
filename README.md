chef generate repo chef-repo

cd chef-repo


knife.rb

current_dir = File.dirname(__FILE__)


log_level :info

log_location STDOUT

node_name "localuser"

client_key "#{current_dir}/localuser.pem"

chef_server_url "http://localhost:8889"

cookbook_path ["#{current_dir}/../cookbooks"]


openssl genrsa -out localuser.pem 2048

chef-client –z


knife node list –z

knife client list –z























from flask import Flask, request
import sqlite3

app = Flask(__name__)

# Create database and table
conn = sqlite3.connect('users.db')
cursor = conn.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS users(
    uname TEXT,
    pass TEXT
)
""")

# Insert sample user
cursor.execute("INSERT INTO users VALUES('achu','1234')")
conn.commit()
conn.close()


@app.route('/')
def home():
    return '''
    <h2>Login Page</h2>
    <form method="post" action="/login">
        Username: <input type="text" name="uname"><br><br>
        Password: <input type="password" name="pass"><br><br>
        <input type="submit" value="Login">
    </form>
    '''

@app.route('/login', methods=['POST'])
def login():
    uname = request.form['uname']
    pwd = request.form['pass']

    conn = sqlite3.connect('users.db')
    cursor = conn.cursor()

    cursor.execute("SELECT * FROM users WHERE uname=? AND pass=?", (uname, pwd))
    result = cursor.fetchone()

    conn.close()

    if result:
        return "<h3>Login Successful</h3>"
    else:
        return "<h3>Invalid Username or Password</h3>"


if __name__ == '__main__':
    app.run(debug=True)



from flask import Flask, jsonify
app = Flask(__name__)

@app.route("/")
def nth_largest():
    nums = [5, 2, 9, 1, 7]
    n = 1
    return jsonify({"nth_largest": sorted(nums, reverse=True)[n-1]})

app.run(port=5004)












