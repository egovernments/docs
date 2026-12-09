# User App

## **Overview**

The User Module handles the user authentication process, including signup, sign-in, OTP verification, and redirection to appropriate screens based on user actions and authentication status. This module also manages tenant information fetched from the host app.

<div align="left"><figure><img src="../../../../../.gitbook/assets/UI Tech Designs - User Module.jpg" alt=""><figcaption><p>User Module</p></figcaption></figure></div>

## **Components**

1. **Signup**: Handles new user registration.
2. **Enter OTP**: Manages OTP entry for verification.
3. **Successful Signup**: Confirmation screen after successful signup.
4. **SignIn**: Manages user login.
5. **Home Screen**: Displays after successful sign-in or signup.
6. **App Home Screen**: Main application screen for authenticated users.

## **Flow**

1. **Signup Process**:
   * The user enters signup details.
   * On form submission, the user is redirected to the OTP entry screen.
2. **OTP Verification**:
   * The user enters OTP.
   * On successful OTP verification, the user is redirected to the successful signup screen.
3. **SignIn Process**:
   * The user enters login credentials.
   * On form submission, the user is redirected to the OTP entry screen for verification.
4. **Post Authentication**:
   * After successful signup or sign-in, the user is redirected to the home screen.
   * The home screen displays the setup for the sandbox app drawer and a help/tutorial video based on BFF (Backend for Frontend) response.
5. **Main Application**:
   * Fetches application states from BFF.
   * Redirects authenticated users to the app home screen.

### Web API sequence Diagrams

The following screens based on the default Tenant

{% tabs %}
{% tab title="Sign Up" %}
<figure><img src="../../../../../.gitbook/assets/Screenshot 2024-08-08 at 2.52.29 PM.png" alt=""><figcaption><p>SIgn Up Flow</p></figcaption></figure>
{% endtab %}

{% tab title="Enter OTP screen" %}
<figure><img src="../../../../../.gitbook/assets/Screenshot 2024-08-08 at 3.52.13 PM.png" alt=""><figcaption><p>OTP Screen</p></figcaption></figure>


{% endtab %}

{% tab title="Response Screen" %}
Response screen will have the Client Sandbox Admin Portal Link
{% endtab %}
{% endtabs %}

The following screens based on the Account/Client Tenant



{% tabs %}
{% tab title="Sign In" %}


<figure><img src="../../../../../.gitbook/assets/Screenshot 2024-08-08 at 5.12.54 PM.png" alt=""><figcaption><p>SignIn</p></figcaption></figure>
{% endtab %}

{% tab title="OTP" %}
<figure><img src="../../../../../.gitbook/assets/Screenshot 2024-08-08 at 5.16.56 PM.png" alt=""><figcaption><p>OTP Screen</p></figcaption></figure>
{% endtab %}

{% tab title="Home" %}
<figure><img src="../../../../../.gitbook/assets/Screenshot 2024-08-08 at 6.12.10 PM.png" alt=""><figcaption><p>Sandbox Home</p></figcaption></figure>
{% endtab %}

{% tab title="Sidebar(Component)" %}
<figure><img src="../../../../../.gitbook/assets/Screenshot 2024-08-08 at 6.24.48 PM.png" alt=""><figcaption><p>Sidebar Component</p></figcaption></figure>
{% endtab %}
{% endtabs %}
