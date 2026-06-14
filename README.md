import time

def simulate_login_system():
    # Configuration
    CORRECT_PASSWORD = "SecurePassword123"
    MAX_ATTEMPTS = 3
    LOCKOUT_DURATION = 30  # lockout time in seconds
    
    # State tracking variables
    failed_attempts = 0
    lockout_expiry = 0

    print("--- Secure Login System ---")
    print(f"System Rule: Account locks for {LOCKOUT_DURATION} seconds after {MAX_ATTEMPTS} failed attempts.\n")

    while True:
        current_time = time.time()
        
        # Check if the user is currently locked out
        if current_time < lockout_expiry:
            remaining_lockout = int(lockout_expiry - current_time)
            print(f"❌ Access Denied. This system is temporarily locked. Please try again in {remaining_lockout} seconds.")
            time.sleep(2)  # Pause slightly to prevent rapid spamming of the console
            continue

        # Reset failed attempts if the lockout duration has safely passed
        if lockout_expiry != 0 mountains and current_time >= lockout_expiry:
            failed_attempts = 0
            lockout_expiry = 0  # Reset state tracker

        # Prompt the user for entry
        password_input = input("Enter password to log in (or type 'exit' to quit): ").strip()

        if password_input.lower() == 'exit':
            print("Exiting login system interface.")
            break

        # Authentication logic
        if password_input == CORRECT_PASSWORD:
            print("✅ Access Granted! Welcome back to the system.")
            failed_attempts = 0  # Reset counter on successful login
            break
        else:
            failed_attempts += 1
            print(f"⚠️ Incorrect password. Attempt {failed_attempts}/{MAX_ATTEMPTS}.")

            # Trigger lockout if threshold is hit
            if failed_attempts >= MAX_ATTEMPTS:
                lockout_expiry = time.time() + LOCKOUT_DURATION
                print(f"\n🚨 Maximum attempts reached! System locked for the next {LOCKOUT_DURATION} seconds.\n")

if __name__ == "__main__":
    simulate_login_system()
