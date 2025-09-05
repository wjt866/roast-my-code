# 🛡️ Security Guardian vs SQL Injection

## The Problem Code

```python
@app.route('/api/user/<user_id>')
def get_user_data(user_id):
    if request.headers.get('Authorization'):
        conn = sqlite3.connect('users.db')
        query = f"SELECT * FROM users WHERE id = {user_id}"
        user = conn.execute(query).fetchone()
        return jsonify({'user': user})
    return "Unauthorized", 401
```

## Security Guardian's Review

🔍 **Security Scan Results**: This endpoint handles user data retrieval with authentication, but several critical vulnerabilities compromise the security posture. The current implementation creates significant risk for data breaches and system compromise.

🚨 **CRITICAL VULNERABILITIES**:
- **SQL Injection** (line 4): Direct string interpolation allows attackers to execute arbitrary SQL. Input like `1; DROP TABLE users; --` could destroy your database. 
  - **Fix**: Use parameterized queries: `conn.execute("SELECT * FROM users WHERE id = ?", (user_id,))`
  - **Business Impact**: Complete database compromise, data theft, service disruption

⚠️ **HIGH-RISK ISSUES**:
- **Weak Authentication** (line 2): Only checking for presence of Authorization header, not validating the token
- **Information Disclosure** (line 5): Returning raw database rows exposes all user fields

🛡️ **Guardian's Verdict**: **BLOCK DEPLOYMENT** - Critical SQL injection vulnerability must be fixed before production.

## The Fixed Code

```python
import jwt
from functools import wraps

def require_auth(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        token = request.headers.get('Authorization')
        if not token:
            return {'error': 'No authorization token provided'}, 401
        
        try:
            # Remove 'Bearer ' prefix if present
            if token.startswith('Bearer '):
                token = token[7:]
            
            payload = jwt.decode(token, app.config['SECRET_KEY'], algorithms=['HS256'])
            request.current_user = payload
        except jwt.InvalidTokenError:
            return {'error': 'Invalid authorization token'}, 401
        
        return f(*args, **kwargs)
    return decorated_function

@app.route('/api/user/<int:user_id>')
@require_auth
def get_user_data(user_id):
    # Authorization check - users can only access their own data
    if request.current_user['user_id'] != user_id:
        return {'error': 'Forbidden: Cannot access other user data'}, 403
    
    try:
        conn = sqlite3.connect('users.db')
        cursor = conn.cursor()
        
        # Parameterized query prevents SQL injection
        cursor.execute(
            "SELECT id, username, email, created_at FROM users WHERE id = ?", 
            (user_id,)
        )
        user = cursor.fetchone()
        
        if not user:
            return {'error': 'User not found'}, 404
        
        # Convert to dict with explicit field mapping
        user_data = {
            'id': user[0],
            'username': user[1],
            'email': user[2],
            'created_at': user[3]
        }
        
        return jsonify({'user': user_data})
    
    except sqlite3.Error as e:
        app.logger.error(f"Database error: {e}")
        return {'error': 'Internal server error'}, 500
    
    finally:
        if conn:
            conn.close()
```

## Security Improvements Made

✅ **SQL Injection Fixed**: Parameterized query with `?` placeholder  
✅ **Proper Authentication**: JWT token validation with secret key  
✅ **Authorization Added**: Users can only access their own data  
✅ **Input Validation**: Flask's `<int:user_id>` route constraint  
✅ **Data Filtering**: Only safe fields returned, no sensitive data exposure  
✅ **Error Handling**: Proper exception handling without information leakage  
✅ **Resource Management**: Database connections properly closed  
✅ **Security Logging**: Errors logged for monitoring

## Attack Scenarios Prevented

| Attack Type | Before | After |
|-------------|--------|--------|
| SQL Injection | `GET /api/user/1; DROP TABLE users; --` → Database destroyed | Parameter safely escaped |
| Data Breach | Any Authorization header → All user data | JWT validation required |
| Privilege Escalation | User 1 can access User 2's data | Authorization check prevents this |
| Information Disclosure | Error messages reveal schema | Generic error messages |

## Security Guardian's Final Verdict

🏰 **Fortress Status**: **SECURE** - All critical vulnerabilities addressed. This code now follows security best practices and can safely handle user data in production environments.
