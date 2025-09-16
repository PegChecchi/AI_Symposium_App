<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rush University AI Symposium 2025</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #2d5016 0%, #4a7c59 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: #2c3e50;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
            flex-wrap: wrap;
        }

        nav a {
            text-decoration: none;
            color: #2c3e50;
            font-weight: 500;
            transition: color 0.3s;
            cursor: pointer;
        }

        nav a:hover {
            color: #2d5016;
        }

        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)),
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23667eea" width="1200" height="600"/><g fill="%23ffffff" opacity="0.1"><circle cx="200" cy="150" r="100"/><circle cx="800" cy="300" r="150"/><circle cx="1000" cy="100" r="80"/></g></svg>');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 6rem 0;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }

        .hero-subtitle {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .event-details {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin: 2rem 0;
        }

        .detail-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 1.5rem;
            border-radius: 10px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .detail-card h3 {
            margin-bottom: 0.5rem;
            color: #DAA520;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 2rem;
        }

        .btn {
            padding: 12px 30px;
            border: none;
            border-radius: 25px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-block;
        }

        .btn-primary {
            background: #2d5016;
            color: white;
        }

        .btn-secondary {
            background: transparent;
            color: white;
            border: 2px solid white;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }

        .section {
            display: none;
            background: white;
            margin: 2rem 0;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }

        .section.active {
            display: block;
        }

        .section-header {
            background: linear-gradient(135deg, #2d5016, #4a7c59);
            color: white;
            padding: 2rem;
        }

        .section-content {
            padding: 2rem;
        }

        .registration-form {
            max-width: 600px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: #2c3e50;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #e1e8ed;
            border-radius: 8px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #2d5016;
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin: 2rem 0;
        }

        .pricing-card {
            background: #f8f9fa;
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            border: 3px solid transparent;
            transition: all 0.3s;
        }

        .pricing-card:hover {
            border-color: #2d5016;
            transform: translateY(-5px);
        }

        .price {
            font-size: 2.5rem;
            font-weight: bold;
            color: #2d5016;
            margin: 1rem 0;
        }

        .schedule-item {
            background: #f8f9fa;
            margin: 1rem 0;
            padding: 1.5rem;
            border-radius: 10px;
            border-left: 4px solid #2d5016;
        }

        .time {
            font-weight: bold;
            color: #2d5016;
            margin-bottom: 0.5rem;
        }

        .speaker-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin: 2rem 0;
        }

        .speaker-card {
            background: #f8f9fa;
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
        }

        .speaker-photo {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(135deg, #2d5016, #4a7c59);
            margin: 0 auto 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 2rem;
            font-weight: bold;
        }

        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2rem;
            }

            .hero-subtitle {
                font-size: 1.1rem;
            }

            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }

            .header-content {
                flex-direction: column;
                gap: 1rem;
            }

            nav ul {
                justify-content: center;
                gap: 1rem;
            }

            .event-details {
                grid-template-columns: 1fr;
            }
        }

        .success-message {
            background: #d4edda;
            color: #155724;
            padding: 1rem;
            border-radius: 8px;
            margin: 1rem 0;
            display: none;
        }

        .abstract-submission {
            background: #e8f5e8;
            padding: 2rem;
            border-radius: 10px;
            margin: 2rem 0;
            border-left: 4px solid #2d5016;
        }

        .countdown {
            background: rgba(255, 255, 255, 0.1);
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            margin: 2rem 0;
        }

        .countdown-timer {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-top: 1rem;
        }

        .countdown-item {
            text-align: center;
        }

        .countdown-number {
            font-size: 2rem;
            font-weight: bold;
            display: block;
        }

        .countdown-label {
            font-size: 0.9rem;
            opacity: 0.8;
        }

        .ce-credit-grid {
            display: grid;
            gap: 1.5rem;
            margin: 2rem 0;
        }

        .ce-credit-item {
            background: #f0f8ff;
            padding: 1.5rem;
            border-radius: 10px;
            border-left: 4px solid #2d5016;
        }

        .ce-credit-item h4 {
            color: #2d5016;
            margin-bottom: 0.5rem;
        }

        .accreditation-box {
            background: #fff8dc;
            padding: 2rem;
            border-radius: 10px;
            margin: 2rem 0;
            border: 2px solid #DAA520;
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">Rush University AI Symposium</div>
                <nav>
                    <ul>
                        <li><a onclick="showSection('home')">Home</a></li>
                        <li><a onclick="showSection('about')">About</a></li>
                        <li><a onclick="showSection('schedule')">Schedule</a></li>
                        <li><a onclick="showSection('speakers')">Speakers</a></li>
                        <li><a onclick="showSection('registration')">Register</a></li>
                        <li><a onclick="showSection('venue')">Venue</a></li>
                        <li><a onclick="showSection('continuing-education')">CE Credits</a></li>
                        <li><a onclick="showSection('committee')">Committee</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <div id="home" class="section active">
        <div class="hero">
            <div class="container">
                <h1>AI in Health Professions Education</h1>
                <p class="hero-subtitle">Transforming Teaching and Learning</p>
                
                <div class="countdown">
                    <h3>Event Countdown</h3>
                    <div class="countdown-timer">
                        <div class="countdown-item">
                            <span class="countdown-number" id="days">--</span>
                            <span class="countdown-label">Days</span>
                        </div>
                        <div class="countdown-item">
                            <span class="countdown-number" id="hours">--</span>
                            <span class="countdown-label">Hours</span>
                        </div>
                        <div class="countdown-item">
                            <span class="countdown-number" id="minutes">--</span>
                            <span class="countdown-label">Minutes</span>
                        </div>
                        <div class="countdown-item">
                            <span class="countdown-number" id="seconds">--</span>
                            <span class="countdown-label">Seconds</span>
                        </div>
                    </div>
                </div>

                <div class="event-details">
                    <div class="detail-card">
                        <h3>📅 Date</h3>
                        <p>Friday, October 3rd, 2025</p>
                    </div>
                    <div class="detail-card">
                        <h3>🕘 Time</h3>
                        <p>8:00 AM - 5:00 PM</p>
                    </div>
                    <div class="detail-card">
                        <h3>📍 Location</h3>
                        <p>Armour Academic Center<br>600 S. Paulina St.<br>Chicago, IL</p>
                    </div>
                    <div class="detail-card">
                        <h3>🎓 CE Credits</h3>
                        <p>7.0 Credits Available<br>
                        <strong>Multiple Disciplines</strong></p>
                    </div>
                </div>

                <div class="cta-buttons">
                    <a href="#" class="btn btn-primary" onclick="showSection('registration')">Register Now</a>
                    <a href="#" class="btn btn-secondary" onclick="showSection('schedule')">View Schedule</a>
                </div>
            </div>
        </div>
    </div>

    <!-- About Section -->
    <div id="about" class="section">
        <div class="container">
            <div class="section-header">
                <h2>About the Symposium</h2>
            </div>
            <div class="section-content">
                <p>The Rush University AI Symposium brings together educators, administrators, clinicians, and technology experts to explore practical applications, ethical considerations, and future directions of AI in medical and health education.</p>
                
                <h3>Learning Objectives</h3>
                <ul>
                    <li>Evaluate at least three AI tools for integration into learners' specific health professions educational settings within the next 6 months</li>
                    <li>Apply evidence-based strategies for incorporating AI technologies into clinical education while addressing ethical considerations</li>
                    <li>Develop an implementation plan for AI-enhanced teaching methods in their own educational practice</li>
                </ul>

                <h3>Program Highlights</h3>
                <div class="abstract-submission">
                    <ul>
                        <li><strong>Keynote Speaker:</strong> Dr. Nawar Shara, Co-Director Georgetown AI CoLab</li>
                        <li><strong>4 Concurrent Tracks:</strong> Panels, Workshops, Clinical Applications, Educational Innovation</li>
                        <li><strong>Poster Session:</strong> Research presentations and educational innovations</li>
                        <li><strong>Networking:</strong> Connect with 200+ healthcare education professionals</li>
                        <li><strong>CE Credits:</strong> 7.0 credits available across multiple disciplines</li>
                    </ul>
                </div>

                <h3>Expected Outcomes</h3>
                <ul>
                    <li>Increased faculty competence in AI integration</li>
                    <li>Identification of collaborative research opportunities</li>
                    <li>Enhanced student engagement with AI tools</li>
                    <li>Establishment of partnerships with industry and academic institutions</li>
                    <li>Implementation of new teaching practices informed by symposium learnings</li>
                </ul>
            </div>
        </div>
    </div>

    <!-- Schedule Section -->
    <div id="schedule" class="section">
        <div class="container">
            <div class="section-header">
                <h2>Event Schedule</h2>
            </div>
            <div class="section-content">
                <div class="schedule-item">
                    <div class="time">8:00 - 8:30 AM</div>
                    <h4>Check-in & Continental Breakfast</h4>
                    <p>Lobby Area - Networking and registration</p>
                </div>

                <div class="schedule-item">
                    <div class="time">8:30 - 9:00 AM</div>
                    <h4>Opening Address</h4>
                    <p><strong>Dr. Robert Higgins</strong> - Rush University Leadership</p>
                </div>

                <div class="schedule-item">
                    <div class="time">9:00 - 10:00 AM</div>
                    <h4>Keynote Address</h4>
                    <p><strong>Dr. Nawar Shara</strong> - "Teaching with AI: Transforming Health Professions Education"</p>
                </div>

                <div class="schedule-item">
                    <div class="time">10:00 - 10:15 AM</div>
                    <h4>Morning Break</h4>
                </div>

                <div class="schedule-item">
                    <div class="time">10:15 - 11:05 AM</div>
                    <h4>Concurrent Session Block 1</h4>
                    <p><strong>Track A:</strong> Panel - AI in Medical School & Residency Selection<br>
                    <strong>Track B:</strong> Clinical Applications<br>
                    <strong>Track C:</strong> Workshop - Navigating AI Governance<br>
                    <strong>Track D:</strong> Education Tools</p>
                </div>

                <div class="schedule-item">
                    <div class="time">11:20 AM - 12:10 PM</div>
                    <h4>Concurrent Session Block 2</h4>
                    <p>Multiple tracks including curriculum design, simulations, and clinical ML</p>
                </div>

                <div class="schedule-item">
                    <div class="time">12:10 - 1:00 PM</div>
                    <h4>Lunch & Networking</h4>
                    <p>Rooms 550A and 550B</p>
                </div>

                <div class="schedule-item">
                    <div class="time">1:00 - 1:50 PM</div>
                    <h4>Poster Session + Workshop</h4>
                    <p>11 poster presentations and student perspective workshop</p>
                </div>

                <div class="schedule-item">
                    <div class="time">2:05 - 2:55 PM</div>
                    <h4>Concurrent Session Block 3</h4>
                    <p>AI competencies, nursing education, and clinical communication</p>
                </div>

                <div class="schedule-item">
                    <div class="time">3:10 - 4:00 PM</div>
                    <h4>Concurrent Session Block 4</h4>
                    <p>Clinical reasoning, governance, and experiential learning</p>
                </div>

                <div class="schedule-item">
                    <div class="time">4:15 - 5:00 PM</div>
                    <h4>Closing Panel Discussion</h4>
                    <p><strong>"From Symposium to Solutions"</strong><br>
                    Moderators: Dr. Angela Solic & Dr. Emily Rush<br>
                    🎁 Giveaways included!</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Speakers Section -->
    <div id="speakers" class="section">
        <div class="container">
            <div class="section-header">
                <h2>Featured Speakers</h2>
            </div>
            <div class="section-content">
                <div class="speaker-grid">
                    <div class="speaker-card">
                        <div class="speaker-photo">NS</div>
                        <h3>Dr. Nawar Shara</h3>
                        <p><strong>Keynote Speaker</strong></p>
                        <p>Co-Director Georgetown AI CoLab<br>
                        Chief of Research Data Science, MedStar Health Research Institute</p>
                    </div>

                    <div class="speaker-card">
                        <div class="speaker-photo">RH</div>
                        <h3>Dr. Robert Higgins</h3>
                        <p><strong>Opening Address</strong></p>
                        <p>Rush University Leadership</p>
                    </div>

                    <div class="speaker-card">
                        <div class="speaker-photo">Panel</div>
                        <h3>Closing Panelists</h3>
                        <p>Dr. Nadine Lerret, Dr. JC Rojas, John Swope, Anna Quon</p>
                        <p>Moderated by Dr. Angela Solic & Dr. Emily Rush</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Registration Section -->
    <div id="registration" class="section">
        <div class="container">
            <div class="section-header">
                <h2>Registration</h2>
            </div>
            <div class="section-content">
                <div class="pricing-grid">
                    <div class="pricing-card">
                        <h3>Student Rate</h3>
                        <div class="price">$50</div>
                        <p>Valid student ID required<br>
                        Includes all meals & CE credits</p>
                    </div>
                    <div class="pricing-card">
                        <h3>Early Bird</h3>
                        <div class="price">$125</div>
                        <p>Register by August 15th<br>
                        Save $25 off regular price</p>
                    </div>
                    <div class="pricing-card">
                        <h3>Faculty Rate</h3>
                        <div class="price">$150</div>
                        <p>LEAP funds eligible<br>
                        Full access to all sessions</p>
                    </div>
                </div>

                <div class="registration-form">
                    <h3>Register Now</h3>
                    <div class="success-message" id="registration-success">
                        Thank you for registering! You will receive a confirmation email shortly.
                    </div>
                    
                    <form id="registration-form">
                        <div class="form-group">
                            <label for="firstName">First Name *</label>
                            <input type="text" id="firstName" name="firstName" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="lastName">Last Name *</label>
                            <input type="text" id="lastName" name="lastName" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="email">Email *</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="institution">Institution/Organization *</label>
                            <input type="text" id="institution" name="institution" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="registrationType">Registration Type *</label>
                            <select id="registrationType" name="registrationType" required>
                                <option value="">Select registration type</option>
                                <option value="student">Student - $50</option>
                                <option value="early-bird">Early Bird - $125</option>
                                <option value="faculty">Faculty - $150</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="ceCredits">CE Credits Needed</label>
                            <select id="ceCredits" name="ceCredits">
                                <option value="">Select if applicable</option>
                                <option value="medicine">Medicine (CME)</option>
                                <option value="nursing">Nursing</option>
                                <option value="pharmacy">Pharmacy</option>
                                <option value="psychology">Psychology</option>
                                <option value="dietetics">Dietetics</option>
                                <option value="social-work">Social Work</option>
                                <option value="pt-ot">Physical/Occupational Therapy</option>
                                <option value="none">No CE credits needed</option>
                            </select>
                        </div>
                        
                        <button type="submit" class="btn btn-primary">Complete Registration</button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <!-- Venue Section -->
    <div id="venue" class="section">
        <div class="container">
            <div class="section-header">
                <h2>Venue & Logistics</h2>
            </div>
            <div class="section-content">
                <div class="event-details">
                    <div class="detail-card">
                        <h3>📍 Location</h3>
                        <p><strong>Armour Academic Center</strong><br>
                        600 S. Paulina St.<br>
                        Chicago, IL 60612</p>
                    </div>
                    <div class="detail-card">
                        <h3>🏢 Check-in</h3>
                        <p><strong>Room 550B</strong><br>
                        Fifth Floor<br>
                        Registration opens 7:30 AM</p>
                    </div>
                    <div class="detail-card">
                        <h3>🚗 Parking</h3>
                        <p><strong>Parking Garage</strong><br>
                        SE corner Paulina & Harrison<br>
                        Pay stations on 4th floor</p>
                    </div>
                    <div class="detail-card">
                        <h3>🚇 Public Transit</h3>
                        <p><strong>Blue Line:</strong> Illinois Medical District<br>
                        <strong>Pink Line:</strong> Polk Station<br>
                        <strong>Buses:</strong> #7, #9, #126, #157</p>
                    </div>
                </div>

                <h3>Contact Information</h3>
                <div class="abstract-submission">
                    <p><strong>Event Email:</strong> CTEI@rush.edu</p>
                    <p><strong>Committee Chair:</strong> Dr. Emily Rush</p>
                    <p><strong>Questions:</strong> Angela_Solic@rush.edu</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Continuing Education Section -->
    <div id="continuing-education" class="section">
        <div class="container">
            <div class="section-header">
                <h2>Continuing Education Credits</h2>
            </div>
            <div class="section-content">
                <div class="accreditation-box">
                    <h3>🏆 Interprofessional Continuing Education</h3>
                    <p><strong>In support of improving patient care, Rush University Medical Center is jointly accredited by the Accreditation Council for Continuing Medical Education (ACCME), the Accreditation Council for Pharmacy Education (ACPE), and the American Nurses Credentialing Center (ANCC), to provide continuing education for the healthcare team.</strong></p>
                </div>

                <h3>Credit Designations by Profession</h3>
                <div class="ce-credit-grid">
                    <div class="ce-credit-item">
                        <h4>Medicine - 7.00 AMA PRA Category 1 Credits™</h4>
                        <p>Rush University Medical Center designates this live activity for a maximum of 7.00 AMA PRA Category 1 Credit(s)™. Physicians should claim only credit commensurate with the extent of their participation in the activity.</p>
                        <p><em>Successful completion of this CME activity, which includes participation in the evaluation component, enables the learner to earn credit toward the CME of the American Board of Surgery's Continuous Certification program.</em></p>
                    </div>

                    <div class="ce-credit-item">
                        <h4>Nursing - 7.00 Contact Hours</h4>
                        <p>Rush University Medical Center designates this live activity for a maximum of 7.00 nursing contact hour(s).</p>
                    </div>

                    <div class="ce-credit-item">
                        <h4>Pharmacy - 7.00 Contact Hours</h4>
                        <p>Rush University Medical Center designates this knowledge-based activity for a maximum of 7.00 contact hour(s) for pharmacists.</p>
                    </div>

                    <div class="ce-credit-item">
                        <h4>Psychology - 7.00 CE Credits</h4>
                        <p>Rush University Medical Center designates this live activity for 7.00 CE credits in psychology. Continuing Education (CE) credits for psychologists are provided through the co-sponsorship of the American Psychological Association (APA) Office of Continuing Education in Psychology (CEP). The APA CEP Office maintains responsibility for the content of the programs.</p>
                    </div>

                    <div class="ce-credit-item">
                        <h4>Dietetics - 7.00 CPEUs</h4>
                        <p>This live activity has been approved by the Commission on Dietetic Registration. Completion of this activity awards 7.00 CPEUs.</p>
                    </div>

                    <div class="ce-credit-item">
                        <h4>Social Work - 7.00 General CE Credits</h4>
                        <p>As a Jointly Accredited Organization, Rush University Medical Center is approved to offer social work continuing education by the Association of Social Work Boards (ASWB) Approved continuing education (ACE) program. Organizations, not individual courses, are approved under this program. Regulatory boards are the final authority on courses accepted for continuing education credit. Social workers completing this course receive 7.00 general continuing education credits.</p>
                    </div>

                    <div class="ce-credit-item">
                        <h4>Physical & Occupational Therapy - 7.00 CE Credits</h4>
                        <p>Rush University Medical Center is an approved provider for physical therapy (216.000378) and occupational therapy (224.000220) by the Illinois Department of Professional Regulation. Rush University Medical Center designates this live activity for 7.00 continuing education credits.</p>
                    </div>
                </div>

                <h3>Requirements to Claim CE Credits</h3>
                <div class="pricing-grid">
                    <div class="pricing-card">
                        <h3>✅ Attendance</h3>
                        <div class="price">Required</div>
                        <p>Must attend the entire session from 8:00 AM - 5:00 PM</p>
                    </div>
                    <div class="pricing-card">
                        <h3>📝 Evaluation</h3>
                        <div class="price">Required</div>
                        <p>Complete event evaluation and generate certificate according to instructions</p>
                    </div>
                </div>

                <h3>Important Disclosure Information</h3>
                <div class="abstract-submission">
                    <h4>Financial Relationships & Commercial Bias</h4>
                    <p>It is the policy of the Interprofessional Continuing Education office at Rush to ensure that its CE activities are independent, free of commercial bias. Therefore, we manage all financial relationships associated with accredited continuing education activities.</p>
                    
                    <p><strong>All individuals in control of content have no relevant financial relationships with ineligible companies.</strong></p>
                    
                    <p>An ineligible company is an entity whose primary business is producing, marketing, selling, re-selling or distributing healthcare products used by or on patients. There is no minimum threshold; individuals must disclose all financial relationships, regardless of the amount, with ineligible companies.</p>

                    <h4>Unapproved Uses of Drugs/Devices</h4>
                    <p>In accordance with requirements of the FDA, the audience is advised that information presented in this continuing medical education activity may contain references to unlabeled or unapproved uses of drugs or devices. Please refer to the FDA approved package insert for each drug/device for full prescribing/utilization information.</p>

                    <h4>Conflict Mitigation</h4>
                    <p>Mechanisms are in place to identify and mitigate any potential conflicts of interest prior to the planning, implementation, or evaluation of the continuing education activity. If a financial relationship is identified for the person in control of content, conflict mitigation strategies will be used to mitigate the financial relationship before they assume their role.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Committee Section -->
    <div id="committee" class="section">
        <div class="container">
            <div class="section-header">
                <h2>Symposium Steering Committee</h2>
            </div>
            <div class="section-content">
                <div class="abstract-submission">
                    <h3>Leadership</h3>
                    <p><strong>Committee Chair:</strong> Emily Rush, PhD</p>
                    <p><strong>Co-Moderators:</strong> Dr. Angela Solic & Dr. Emily Rush</p>
                </div>

                <h3>Steering Committee Members</h3>
                <div class="speaker-grid">
                    <div class="speaker-card">
                        <h4>Margaret (Peg) Checchi</h4>
                        <p>Marketing Lead<br>Catering Lead<br>External Professional Organizations Outreach</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Piper Hansen</h4>
                        <p>Committee Member<br>Program Development</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Dr. Nadine Lerret</h4>
                        <p>Dean of AI and Innovation<br>Closing Panel Participant</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Daniel Martin</h4>
                        <p>Registration Portal & Payment Processing<br>Website Technical Coordination<br>Registration Analytics</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Claudia Martinez</h4>
                        <p>College of Health Sciences Lead<br>Call for Papers Development<br>CHS Faculty & Student Outreach</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Dr. Rahul Patwari</h4>
                        <p>Committee Member<br>AI Integration Advisor</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Dr. Juan Carlos (JC) Rojas</h4>
                        <p>Department of Medicine Outreach<br>Chief Residents Network<br>Closing Panel Participant</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Jessen Schiebout</h4>
                        <p>Committee Member<br>Microsoft Partnership Liaison</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Dr. Angela Solic</h4>
                        <p>Internal Marketing Coordination<br>CTEI Listserv Management<br>Closing Session Co-Moderator</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Dr. Barbara Swanson</h4>
                        <p>College of Nursing Lead<br>Abstract Review Coordination<br>Program Directors Network</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Amarjit Virdi</h4>
                        <p>Committee Member<br>Program Support</p>
                    </div>
                    <div class="speaker-card">
                        <h4>Lynette Washington</h4>
                        <p>Committee Member<br>Facilities & Logistics Support</p>
                    </div>
                </div>

                <h3>Closing Panel Participants</h3>
                <div class="abstract-submission">
                    <p><strong>Moderators:</strong> Dr. Angela Solic & Dr. Emily Rush</p>
                    <p><strong>Panelists:</strong></p>
                    <ul>
                        <li>Dr. Nadine Lerret - Dean of AI and Innovation</li>
                        <li>Dr. JC Rojas - Clinical Perspective</li>
                        <li>John Swope - Industry/Technology Perspective</li>
                        <li>Anna Quon - Educational Innovation</li>
                    </ul>
                </div>

                <h3>Special Thanks</h3>
                <div class="pricing-grid">
                    <div class="pricing-card">
                        <h3>CTEI</h3>
                        <p>Center for Teaching Excellence & Innovation<br>Event coordination and support</p>
                    </div>
                    <div class="pricing-card">
                        <h3>Student Representatives</h3>
                        <p>One student representative from each college contributing to planning</p>
                    </div>
                    <div class="pricing-card">
                        <h3>Pamela Staten, MSHM</h3>
                        <p>Manager, Administrative Support<br>Office of Institutional Effectiveness<br>Rush University<br>600 S. Paulina Street, Suite 919-L<br>Armour Academic Facility</p>
                    </div>
                    <div class="pricing-card">
                        <h3>LaTasha Pryor</h3>
                        <p>Assistant to Vice Provost<br>Chief Knowledge Officer<br>Rush University | Division of Academic Affairs<br>600 S. Paulina Street, AAC 919<br>Chicago, IL 60612</p>
                    </div>
                </div>

                <h3>Contact the Committee</h3>
                <div class="abstract-submission">
                    <p><strong>General Inquiries:</strong> CTEI@rush.edu</p>
                    <p><strong>Angela Solic:</strong> Angela_Solic@rush.edu</p>
                    <p><strong>Margaret Checchi:</strong> Margaret_Checchi@rush.edu</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Navigation functionality
        function showSection(sectionId) {
            // Hide all sections
            const sections = document.querySelectorAll('.section');
            sections.forEach(section => section.classList.remove('active'));
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Scroll to top when changing sections
            window.scrollTo(0, 0);
        }

        // Countdown timer
        function updateCountdown() {
            const eventDate = new Date('October 3, 2025 08:00:00').getTime();
            const now = new Date().getTime();
            const distance = eventDate - now;

            if (distance > 0) {
                const days = Math.floor(distance / (1000 * 60 * 60 * 24));
                const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
                const seconds = Math.floor((distance % (1000 * 60)) / 1000);

                document.getElementById('days').textContent = days;
                document.getElementById('hours').textContent = hours;
                document.getElementById('minutes').textContent = minutes;
                document.getElementById('seconds').textContent = seconds;
            } else {
                document.getElementById('days').textContent = '0';
                document.getElementById('hours').textContent = '0';
                document.getElementById('minutes').textContent = '0';
                document.getElementById('seconds').textContent = '0';
            }
        }

        // Update countdown every second
        setInterval(updateCountdown, 1000);
        updateCountdown(); // Initial call

        // Form submission
        document.getElementById('registration-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Simulate form submission
            const formData = new FormData(this);
            const registrationData = Object.fromEntries(formData);
            
            // Store in localStorage for demo purposes
            const registrations = JSON.parse(localStorage.getItem('registrations') || '[]');
            registrations.push({
                ...registrationData,
                timestamp: new Date().toISOString(),
                id: Date.now()
            });
            localStorage.setItem('registrations', JSON.stringify(registrations));
            
            // Show success message
            document.getElementById('registration-success').style.display = 'block';
            this.reset();
            
            // Hide success message after 5 seconds
            setTimeout(() => {
                document.getElementById('registration-success').style.display = 'none';
            }, 5000);
            
            console.log('Registration submitted:', registrationData);
        });

        // Add loading animation for form submissions
        function addLoadingState(button) {
            const originalText = button.textContent;
            button.textContent = 'Processing...';
            button.disabled = true;
            
            setTimeout(() => {
                button.textContent = originalText;
                button.disabled = false;
            }, 2000);
        }

        // Add to form submit handlers
        document.querySelectorAll('form').forEach(form => {
            form.addEventListener('submit', function(e) {
                const submitButton = this.querySelector('button[type="submit"]');
                if (submitButton) {
                    addLoadingState(submitButton);
                }
            });
        });

        // Smooth scrolling for internal navigation
        document.querySelectorAll('nav a').forEach(link => {
            link.addEventListener('click', function(e) {
                // Prevent jumping to top when clicking nav links
                e.preventDefault();
            });
        });
    </script>
</body>
</html>
