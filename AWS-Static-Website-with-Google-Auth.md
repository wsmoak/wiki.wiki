Let me outline a solution using AWS services to host a static website with Google authentication.

```mermaid
graph LR
    U(User) --> CF(CloudFront)
    CF --> L(Lambda@Edge)
    L --> G(Google OAuth)
    G --> L
    L --> CF
    CF --> S3(S3 Bucket)
    S3 --> CF
    CF --> U

    subgraph "Edge Authentication"
        L
    end

    subgraph "Content Hosting"
        S3
    end

    classDef service fill:#ff9900,stroke:#232f3e,stroke-width:2px;
    class CF,S3,L service;
    classDef external fill:#4285f4,stroke:#000000,stroke-width:2px;
    class G external;
    classDef user fill:#d3d3d3,stroke:#232f3e,stroke-width:2px;
    class U user;

```

Here's what you'll need to set up this architecture:

1. **S3 Bucket**
- Create a bucket to host your static files
- Enable static website hosting
- Set up a bucket policy to only allow access from CloudFront

2. **CloudFront Distribution**
- Create a distribution pointing to your S3 bucket
- Configure HTTPS using an ACM certificate
- Set up custom error responses for authentication failures

3. **Lambda@Edge**
- Create a Lambda function to handle authentication
- Deploy it to CloudFront's edge locations
- Configure it to run on Viewer Request events
- Handle OAuth flow with Google

4. **Google OAuth Configuration**
- Set up a project in Google Cloud Console
- Create OAuth 2.0 credentials
- Configure authorized redirect URIs

Here's an example of the Lambda@Edge function structure:

```javascript
exports.handler = async (event) => {
    const request = event.Records[0].cf.request;
    
    // Check for auth cookie
    const cookies = parseCookies(request.headers.cookie || []);
    if (isValidSession(cookies)) {
        return request;
    }
    
    // Handle OAuth callback
    if (request.uri.startsWith('/oauth/callback')) {
        return handleCallback(request);
    }
    
    // Redirect to Google login
    return generateLoginRedirect();
};
```

Would you like me to provide more detailed implementation steps for any of these components? For example, I could show you:
- The complete Lambda function code
- S3 bucket policy configuration
- CloudFront distribution settings
- Step-by-step Google OAuth setup

----

I'll break down the implementation steps in detail.



Step 1: Domain and Certificate Setup
1. Register your domain in Route 53 (or configure your existing domain)
2. Request an SSL certificate in ACM
   ```bash
   aws acm request-certificate --domain-name yourdomain.com --validation-method DNS
   ```
3. Create DNS validation records in Route 53

Step 2: S3 Bucket Setup
1. Create an S3 bucket (name it your-domain.com)
   ```bash
   aws s3 mb s3://your-domain.com
   ```
2. Enable static website hosting:
   ```json
   {
       "IndexDocument": {
           "Suffix": "index.html"
       },
       "ErrorDocument": {
           "Key": "error.html"
       }
   }
   ```
3. Apply this bucket policy (only allows CloudFront access):
   ```json
   {
       "Version": "2012-10-17",
       "Statement": [{
           "Effect": "Allow",
           "Principal": {
               "Service": "cloudfront.amazonaws.com"
           },
           "Action": "s3:GetObject",
           "Resource": "arn:aws:s3:::your-domain.com/*",
           "Condition": {
               "StringEquals": {
                   "AWS:SourceArn": "arn:aws:cloudfront::<YOUR_ACCOUNT_ID>:distribution/<YOUR_DIST_ID>"
               }
           }
       }]
   }
   ```

Step 3: Google OAuth Setup
1. Go to Google Cloud Console
2. Create a new project
3. Enable OAuth 2.0 API
4. Create OAuth 2.0 credentials
   - Set authorized redirect URI: https://your-domain.com/oauth/callback
   - Save Client ID and Client Secret
5. Configure allowed domains and scopes

Step 4: Lambda@Edge Function
1. Create a new Lambda function in us-east-1 (required for Lambda@Edge)
2. Basic function structure:
   ```javascript
   exports.handler = async (event) => {
       const request = event.Records[0].cf.request;
       const headers = request.headers;
       const cookies = parseCookies(headers.cookie || []);
       
       // Protected paths - adjust as needed
       const protectedPaths = ['/private', '/dashboard'];
       
       // Skip auth for public paths
       if (!isProtectedPath(request.uri, protectedPaths)) {
           return request;
       }
       
       // Check for valid session
       if (cookies.session && await validateSession(cookies.session)) {
           return request;
       }
       
       // Handle OAuth callback
       if (request.uri === '/oauth/callback') {
           return await handleOAuthCallback(request);
       }
       
       // Redirect to Google login
       return {
           status: '302',
           statusDescription: 'Found',
           headers: {
               'location': [{
                   key: 'Location',
                   value: generateGoogleAuthURL()
               }]
           }
       };
   };
   ```
3. Configure the function for:
   - Node.js 18.x runtime
   - Maximum memory: 128 MB
   - Timeout: 5 seconds (maximum for viewer request)
4. Publish a version and note the ARN

Step 5: CloudFront Setup
1. Create a CloudFront distribution
   - Origin: Your S3 bucket
   - Viewer protocol policy: Redirect HTTP to HTTPS
   - Price class: Choose based on your needs
2. Configure Lambda@Edge triggers:
   - Event type: Viewer Request
   - Lambda ARN: Your published function version ARN
3. Configure custom error responses:
   - 403 → /index.html (200)
   - 404 → /index.html (200)
4. Configure cache behaviors:
   - Default TTL: 0 for authenticated pages
   - Forward cookies: Whitelist (session)
   - Forward query strings: Yes

Step 6: DNS Configuration
1. Create an A record in Route 53
   - Alias to your CloudFront distribution
   - Name: your-domain.com
2. Optional: Create a www record

Step 7: Deploy Your Static Site
1. Build your static site
2. Add authentication check to your frontend code:
   ```javascript
   // Check auth status on app load
   if (isProtectedRoute() && !getCookie('session')) {
       window.location.href = '/oauth/callback';
   }
   ```
3. Upload to S3:
   ```bash
   aws s3 sync ./build s3://your-domain.com
   ```

Final Steps:
1. Test the authentication flow
2. Verify SSL/TLS is working
3. Check CloudWatch Logs for Lambda@Edge execution
4. Set up monitoring and alerts

Security Considerations:
- Store OAuth secrets in AWS Secrets Manager
- Implement CSRF protection
- Set secure and HTTP-only flags on cookies
- Implement proper session management
- Consider adding rate limiting
- Regular security audits

Would you like me to elaborate on any of these steps or show you the complete Lambda function implementation?

---

Let me fix the diagram to be GitHub-compatible.

[moved above] 

I've simplified the diagram to be more GitHub-friendly while maintaining clarity:
1. Removed the numbered labels that were causing issues
2. Added AWS-themed styling (orange for AWS services)
3. Added Google-themed styling (blue) for the OAuth component
4. Made the flow clearer with distinct node shapes using parentheses
5. Kept the subgraphs to group related services

The flow remains the same:
1. User requests the website through CloudFront
2. Lambda@Edge checks authentication
3. If not authenticated, redirects to Google OAuth
4. Google returns authentication token
5. Lambda@Edge validates and sets cookies
6. CloudFront serves content from S3
7. Content is delivered to the user

Would you like me to modify the styling or structure further?

Original Mermaid diagram with problems in GitHub wiki is

```mermaid
flowchart LR
    U[User] -->|1. Request| CF[CloudFront]
    CF -->|2. Auth Check| L[Lambda@Edge]
    L -->|3. Redirect| G[Google OAuth]
    G -->|4. Auth Token| L
    L -->|5. Set Cookie| CF
    CF -->|6. If Authorized| S3[S3 Bucket]
    S3 -->|7. Static Content| CF
    CF -->|8. Serve| U

    subgraph "Edge Authentication"
        L
    end

    subgraph "Content Hosting"
        S3
    end

```

-----

With Google Workspace and a company domain 

Yes, there are important differences when using Google Workspace (formerly G Suite) for authentication with a specific company domain. Here are the key changes:

1. **Google Cloud Console Setup**
- Create OAuth credentials specifically for your Workspace domain
- Restrict allowed domains to your company domain (e.g., `@yourcompany.com`)
- Configure additional scopes for Workspace-specific info like org structure
- Set up API access to Directory API if you need user groups/org details

2. **Lambda@Edge Changes**
```javascript
// Additional validation in the auth handler
const validateWorkspaceUser = async (payload) => {
    // Verify email domain
    if (!payload.email.endsWith('@yourcompany.com')) {
        return false;
    }
    
    // Optional: Check if user is still active in Workspace
    // Optional: Check user's groups/org unit
    return true;
};
```

3. **Security Considerations**
- Set up SAML SSO for stronger security (alternative to OAuth)
- Configure session length based on your company policy
- Consider implementing IP allowlisting for additional security
- Set up MFA requirements through Workspace admin

4. **Additional Features Available**
- Access to user's organizational unit
- Group membership information
- Directory lookup capabilities
- Workspace-specific user attributes
- Ability to enforce Workspace-level security policies

5. **Authorization Options**
- Use Google Groups for role-based access
- Implement access controls based on organizational units
- Utilize Workspace user attributes for permissions
- Set up department-based content restrictions

Would you like me to:
1. Show the complete Lambda code with Workspace-specific checks?
2. Explain how to set up SAML SSO instead of OAuth?
3. Detail the Google Workspace admin configuration steps?

