                          
  # Web Frontend Test Report — MVP Milestone

  **Framework:** Vitest + React Testing Library                                 
  **Run date:** 2026-04-11
  **Result: 51 passed, 0 failed**                                               
                                                                                
  ---
                                                                                
  ## Summary      

  | Test File | Tests | Status |
  |-----------|-------|--------|
  | `services/__tests__/auth.test.js` | 19 | ✅ All passed |
  | `services/__tests__/api.test.js` | 5 | ✅ All passed |                      
  | `components/__tests__/RequestMentorshipModal.test.jsx` | 10 | ✅ All passed 
  |                                                                             
  | `pages/__tests__/HomePage.test.jsx` | 8 | ✅ All passed |                   
  | `pages/__tests__/ExplorePage.test.jsx` | 8 | ✅ All passed |                
                  
  ---                                                                           
                  
  ## Detailed Results

  ### API - Auth (`auth.test.js`)                                               
  - ✅ registerUser → sends POST to /api/auth/register with correct body
  - ✅ registerUser → throws error message on failure                           
  - ✅ loginUser → sends POST to /api/auth/login with email and password        
  - ✅ loginUser → returns sessionToken, role, and userId on success            
  - ✅ loginUser → throws error message on invalid credentials                  
  - ✅ forgotPassword → sends POST to /api/auth/forgot-password with email
  - ✅ forgotPassword → throws error message on failure                         
  - ✅ resetPassword → sends POST to /api/auth/reset-password with token and
  newPassword                                                                   
  - ✅ resetPassword → throws error message on failure
  - ✅ verifyEmail → sends GET to /api/auth/verify-email with token as query    
  param
  - ✅ verifyEmail → encodes special characters in token                        
  - ✅ verifyEmail → throws on invalid token
  - ✅ resendVerification → sends POST to /api/auth/resend-verification with    
  email
  - ✅ resendVerification → throws on failure                                   
  - ✅ validateResetToken → sends GET to /api/auth/validate-reset-token with    
  token as query param
  - ✅ validateResetToken → encodes special characters in token                 
  - ✅ validateResetToken → throws on expired token
  - ✅ handleResponse → uses error field when message is absent                 
  - ✅ handleResponse → falls back to statusText when body is not JSON          
                                                                                
  ### API - Mentorship Features (`api.test.js`)                                 
  - ✅ getMatchingMentors calls correct endpoint with auth header               
  - ✅ getMatchingMentors appends keyword to query                              
  - ✅ getSentMentorshipRequests calls /api/mentorship-requests/sent with auth
  header                                                                        
  - ✅ getAllMentors calls /api/users/mentors with auth header
  - ✅ createMentorshipRequest calls /api/mentorship-requests correctly         
                                                                                
  ### RequestMentorshipModal Component                                          
  - ✅ renders nothing when visible is false                                    
  - ✅ renders correctly when visible is true
  - ✅ enables submit button even with empty message                            
  - ✅ disables submit button when loading=true
  - ✅ disables submit button when message exceeds 500 characters               
  - ✅ calls onSubmit with trimmed message
  - ✅ calls onClose when Escape is pressed                                     
  - ✅ calls onClose when overlay is clicked
  - ✅ does NOT call onClose when modal content is clicked                      
  - ✅ displays error message when error prop is present                        
  - ✅ updates character count as user types                                    
                                                                                
  ### HomePage Component                                                        
  - ✅ for MENTOR role, renders Dashboard with Incoming Requests and Active     
  Mentorships sections                                                          
  - ✅ for MENTOR, shows mentor stats row
  - ✅ for MENTOR with a pending request, shows the mentee name in Incoming     
  Requests                                                                      
  - ✅ for MENTOR with an active mentorship, shows the mentee in Active         
  Mentorships                                                                   
  - ✅ for MENTEE with no active mentor, shows prompt to Go to Explore
  - ✅ for MENTEE, does not render incoming requests or active mentorships      
  sections                                                                      
  - ✅ for MENTOR, does not render find-your-mentor prompt                      
                                                                                
  ### ExplorePage Component                                                     
  - ✅ for MENTOR role, renders Find Mentees page and does not render Send
  Request button                                                          
  - ✅ shows loading state and then renders mentor cards                        
  - ✅ Send Request button disables and shows "At Capacity" when mentor is full
  - ✅ Send Request button shows "Request Sent" when mentor is in requestSentIds
  - ✅ shows active mentor banner when mentee has an active mentorship          
  - ✅ clicking Send Request opens modal, sending request shows toast & updates 
  UI                                                                            
  - ✅ keyword search filters mentors by name, expertise, interests             
  - ✅ chip filter applies correctly                                            
                                                                                
  ---                                                                           
     
  [junit.xml](link-to-raw-junit.xml)                                            
                                                                                
  ---
