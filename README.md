# Global-Immigration-Services-
Welcome to Global Immigration Services 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Immigration Programs Filter</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            background: white;
            border-radius: 20px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
            padding: 40px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            font-weight: 700;
            letter-spacing: -0.5px;
        }

        .header p {
            font-size: 1.1rem;
            opacity: 0.9;
            max-width: 600px;
            margin: 0 auto;
            line-height: 1.6;
        }

        .filter-tabs {
            display: flex;
            background: #f8fafc;
            border-bottom: 3px solid #e2e8f0;
            overflow-x: auto;
        }

        .tab-btn {
            flex: 1;
            padding: 20px 30px;
            border: none;
            background: transparent;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            color: #64748b;
            transition: all 0.3s ease;
            position: relative;
            white-space: nowrap;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .tab-btn:hover {
            color: #1e3c72;
            background: rgba(30, 60, 114, 0.05);
        }

        .tab-btn.active {
            color: #1e3c72;
            background: white;
        }

        .tab-btn.active::after {
            content: '';
            position: absolute;
            bottom: -3px;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #667eea, #764ba2);
        }

        .tab-icon {
            width: 24px;
            height: 24px;
        }

        .filter-controls {
            padding: 30px 40px;
            background: #f8fafc;
            border-bottom: 1px solid #e2e8f0;
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
            align-items: center;
        }

        .filter-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
            flex: 1;
            min-width: 200px;
        }

        .filter-group label {
            font-size: 0.875rem;
            font-weight: 600;
            color: #475569;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .filter-group select,
        .filter-group input {
            padding: 12px 16px;
            border: 2px solid #e2e8f0;
            border-radius: 10px;
            font-size: 1rem;
            background: white;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .filter-group select:focus,
        .filter-group input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .reset-btn {
            padding: 12px 24px;
            background: white;
            border: 2px solid #e2e8f0;
            border-radius: 10px;
            color: #64748b;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            align-self: flex-end;
        }

        .reset-btn:hover {
            border-color: #ef4444;
            color: #ef4444;
            background: #fef2f2;
        }

        .content-area {
            padding: 40px;
            min-height: 500px;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
            animation: fadeIn 0.4s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .programs-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 25px;
        }

        .program-card {
            background: white;
            border: 2px solid #e2e8f0;
            border-radius: 16px;
            padding: 30px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .program-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, #667eea, #764ba2);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .program-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px -15px rgba(0, 0, 0, 0.1);
            border-color: #667eea;
        }

        .program-card:hover::before {
            transform: scaleX(1);
        }

        .card-badge {
            display: inline-block;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 15px;
        }

        .badge-hot {
            background: #fef3c7;
            color: #92400e;
        }

        .badge-new {
            background: #dbeafe;
            color: #1e40af;
        }

        .badge-premium {
            background: #fce7f3;
            color: #9d174d;
        }

        .card-title {
            font-size: 1.25rem;
            font-weight: 700;
            color: #1e293b;
            margin-bottom: 10px;
            line-height: 1.4;
        }

        .card-country {
            display: flex;
            align-items: center;
            gap: 8px;
            color: #64748b;
            font-size: 0.95rem;
            margin-bottom: 15px;
            font-weight: 500;
        }

        .card-description {
            color: #475569;
            line-height: 1.6;
            margin-bottom: 20px;
            font-size: 0.95rem;
        }

        .card-features {
            list-style: none;
            margin-bottom: 25px;
        }

        .card-features li {
            padding: 8px 0;
            color: #334155;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 10px;
            border-bottom: 1px solid #f1f5f9;
        }

        .card-features li:last-child {
            border-bottom: none;
        }

        .feature-icon {
            color: #10b981;
            font-weight: bold;
        }

        .card-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 20px;
            border-top: 2px solid #f1f5f9;
        }

        .card-price {
            font-size: 1.5rem;
            font-weight: 800;
            color: #1e3c72;
        }

        .card-price span {
            font-size: 0.875rem;
            color: #64748b;
            font-weight: 500;
        }

        .cta-btn {
            padding: 12px 24px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            font-size: 0.875rem;
        }

        .cta-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 20px -5px rgba(102, 126, 234, 0.4);
        }

        .stats-bar {
            display: flex;
            justify-content: space-around;
            padding: 30px 40px;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
        }

        .stat-item {
            text-align: center;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 800;
            display: block;
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 0.875rem;
            opacity: 0.9;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .no-results {
            text-align: center;
            padding: 60px 20px;
            color: #64748b;
        }

        .no-results-icon {
            font-size: 4rem;
            margin-bottom: 20px;
            opacity: 0.3;
        }

        /* MODAL STYLES */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(5px);
            z-index: 1000;
            justify-content: center;
            align-items: center;
            padding: 20px;
            animation: fadeIn 0.3s ease;
        }

        .modal-overlay.active {
            display: flex;
        }

        .modal-container {
            background: white;
            border-radius: 24px;
            width: 100%;
            max-width: 800px;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            animation: slideUp 0.4s ease;
        }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .modal-header {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
            padding: 30px 40px;
            position: relative;
        }

        .modal-header h2 {
            font-size: 1.75rem;
            margin-bottom: 8px;
            font-weight: 700;
        }

        .modal-header p {
            opacity: 0.9;
            font-size: 1rem;
        }

        .modal-close {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.2);
            border: none;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
        }

        .modal-close:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: rotate(90deg);
        }

        .modal-body {
            padding: 40px;
        }

        .form-progress {
            display: flex;
            justify-content: space-between;
            margin-bottom: 40px;
            position: relative;
        }

        .form-progress::before {
            content: '';
            position: absolute;
            top: 20px;
            left: 0;
            right: 0;
            height: 4px;
            background: #e2e8f0;
            z-index: 0;
        }

        .progress-step {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
            position: relative;
            z-index: 1;
            background: white;
            padding: 0 10px;
        }

        .step-number {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            background: #e2e8f0;
            color: #64748b;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 1rem;
            transition: all 0.3s ease;
            border: 3px solid white;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .progress-step.active .step-number {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            transform: scale(1.1);
        }

        .progress-step.completed .step-number {
            background: #10b981;
            color: white;
        }

        .step-label {
            font-size: 0.75rem;
            font-weight: 600;
            color: #64748b;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .progress-step.active .step-label {
            color: #1e3c72;
        }

        .form-section {
            display: none;
        }

        .form-section.active {
            display: block;
            animation: fadeIn 0.4s ease;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 24px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .form-group.full-width {
            grid-column: 1 / -1;
        }

        .form-group label {
            font-size: 0.875rem;
            font-weight: 600;
            color: #374151;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .required {
            color: #ef4444;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            padding: 14px 16px;
            border: 2px solid #e5e7eb;
            border-radius: 12px;
            font-size: 1rem;
            transition: all 0.3s ease;
            background: #f9fafb;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #667eea;
            background: white;
            box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        .form-navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 40px;
            padding-top: 30px;
            border-top: 2px solid #f3f4f6;
        }

        .btn-secondary {
            padding: 14px 28px;
            background: white;
            border: 2px solid #e5e7eb;
            border-radius: 12px;
            color: #374151;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .btn-secondary:hover {
            border-color: #667eea;
            color: #667eea;
            background: #f5f3ff;
        }

        .btn-primary {
            padding: 14px 32px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border: none;
            border-radius: 12px;
            color: white;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 4px 6px -1px rgba(102, 126, 234, 0.2);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px -5px rgba(102, 126, 234, 0.4);
        }

        .btn-primary:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        /* SUCCESS NOTIFICATION */
        .success-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(8px);
            z-index: 2000;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .success-overlay.active {
            display: flex;
        }

        .success-card {
            background: white;
            border-radius: 24px;
            padding: 60px;
            text-align: center;
            max-width: 600px;
            width: 100%;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            animation: scaleIn 0.4s ease;
            position: relative;
            overflow: hidden;
        }

        @keyframes scaleIn {
            from { opacity: 0; transform: scale(0.8); }
            to { opacity: 1; transform: scale(1); }
        }

        .success-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 6px;
            background: linear-gradient(90deg, #10b981, #34d399);
        }

        .success-icon {
            width: 100px;
            height: 100px;
            background: linear-gradient(135deg, #10b981 0%, #34d399 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 30px;
            font-size: 3rem;
            color: white;
            box-shadow: 0 10px 25px -5px rgba(16, 185, 129, 0.4);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .success-card h2 {
            font-size: 2rem;
            color: #1f2937;
            margin-bottom: 16px;
            font-weight: 700;
        }

        .success-card > p {
            color: #6b7280;
            font-size: 1.1rem;
            line-height: 1.6;
            margin-bottom: 30px;
        }

        .application-number-box {
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
            border: 2px dashed #3b82f6;
            border-radius: 16px;
            padding: 30px;
            margin-bottom: 30px;
        }

        .application-label {
            font-size: 0.875rem;
            color: #6b7280;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .application-number {
            font-size: 2.5rem;
            font-weight: 800;
            color: #1e40af;
            font-family: 'Courier New', monospace;
            letter-spacing: 2px;
        }

        .success-details {
            background: #f9fafb;
            border-radius: 12px;
            padding: 24px;
            margin-bottom: 30px;
            text-align: left;
        }

        .detail-row {
            display: flex;
            justify-content: space-between;
            padding: 12px 0;
            border-bottom: 1px solid #e5e7eb;
        }

        .detail-row:last-child {
            border-bottom: none;
        }

        .detail-label {
            color: #6b7280;
            font-weight: 500;
        }

        .detail-value {
            color: #1f2937;
            font-weight: 600;
        }

        .btn-close-success {
            padding: 16px 40px;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            border: none;
            border-radius: 12px;
            color: white;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 100%;
        }

        .btn-close-success:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px -5px rgba(30, 60, 114, 0.4);
        }

        .selected-program-display {
            background: linear-gradient(135deg, #f3f4f6 0%, #e5e7eb 100%);
            border-radius: 12px;
            padding: 16px 20px;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            gap: 12px;
            border-left: 4px solid #667eea;
        }

        .selected-program-display .label {
            font-size: 0.875rem;
            color: #6b7280;
            font-weight: 500;
        }

        .selected-program-display .value {
            font-size: 1.125rem;
            color: #1e3c72;
            font-weight: 700;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 1.75rem;
            }
            
            .filter-controls {
                padding: 20px;
            }
            
            .content-area {
                padding: 20px;
            }
            
            .programs-grid {
                grid-template-columns: 1fr;
            }
            
            .stats-bar {
                flex-direction: column;
                gap: 20px;
            }

            .form-grid {
                grid-template-columns: 1fr;
            }

            .modal-header {
                padding: 20px 24px;
            }

            .modal-body {
                padding: 24px;
            }

            .success-card {
                padding: 40px 24px;
            }

            .application-number {
                font-size: 1.75rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🌍 Global Immigration Programs</h1>
            <p>Discover your pathway to a new life. Filter through top-tier work, study, and visit visa programs from leading destinations worldwide.</p>
        </div>

        <div class="stats-bar">
            <div class="stat-item">
                <span class="stat-number">50+</span>
                <span class="stat-label">Programs</span>
            </div>
            <div class="stat-item">
                <span class="stat-number">25+</span>
                <span class="stat-label">Countries</span>
            </div>
            <div class="stat-item">
                <span class="stat-number">98%</span>
                <span class="stat-label">Success Rate</span>
            </div>
            <div class="stat-item">
                <span class="stat-number">24h</span>
                <span class="stat-label">Response Time</span>
            </div>
        </div>

        <div class="filter-tabs">
            <button class="tab-btn active" onclick="switchTab('work')">
                <svg class="tab-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                </svg>
                Work Programs
            </button>
            <button class="tab-btn" onclick="switchTab('study')">
                <svg class="tab-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l9-5-9-5-9 5 9 5z"></path>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z"></path>
                </svg>
                Study Programs
            </button>
            <button class="tab-btn" onclick="switchTab('visit')">
                <svg class="tab-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                </svg>
                Visit & Tourist
            </button>
        </div>

        <div class="filter-controls">
            <div class="filter-group">
                <label>Destination Country</label>
                <select id="countryFilter" onchange="filterPrograms()">
                    <option value="all">All Countries</option>
                    <option value="germany">Germany</option>
                    <option value="canada">Canada</option>
                    <option value="australia">Australia</option>
                    <option value="uk">United Kingdom</option>
                    <option value="usa">United States</option>
                    <option value="newzealand">New Zealand</option>
                </select>
            </div>
            <div class="filter-group">
                <label>Processing Time</label>
                <select id="timeFilter" onchange="filterPrograms()">
                    <option value="all">Any Duration</option>
                    <option value="fast">Fast Track (1-3 months)</option>
                    <option value="standard">Standard (3-6 months)</option>
                    <option value="extended">Extended (6+ months)</option>
                </select>
            </div>
            <div class="filter-group">
                <label>Investment Required</label>
                <select id="investmentFilter" onchange="filterPrograms()">
                    <option value="all">Any Amount</option>
                    <option value="low">Under $5,000</option>
                    <option value="medium">$5,000 - $15,000</option>
                    <option value="high">$15,000+</option>
                </select>
            </div>
            <button class="reset-btn" onclick="resetFilters()">Reset Filters</button>
        </div>

        <div class="content-area">
            <!-- WORK PROGRAMS -->
            <div id="work" class="tab-content active">
                <div class="programs-grid" id="workGrid">
                    <!-- Germany Opportunity Card -->
                    <div class="program-card" data-country="germany" data-time="standard" data-investment="low">
                        <span class="card-badge badge-hot">Most Popular</span>
                        <h3 class="card-title">Germany Opportunity Card</h3>
                        <div class="card-country">🇩🇪 Germany • Job Seeker Visa</div>
                        <p class="card-description">The new points-based system allowing skilled workers to enter Germany for up to 1 year to find employment. No job offer required upfront.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> Valid for 12 months (extendable)</li>
                            <li><span class="feature-icon">✓</span> Points-based eligibility (6 points minimum)</li>
                            <li><span class="feature-icon">✓</span> Part-time work allowed (20 hrs/week)</li>
                            <li><span class="feature-icon">✓</span> Pathway to permanent residence</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">€75 <span>+ blocked account</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Germany Opportunity Card', 'Work Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- Germany EU Blue Card -->
                    <div class="program-card" data-country="germany" data-time="fast" data-investment="low">
                        <span class="card-badge badge-premium">Premium</span>
                        <h3 class="card-title">Germany EU Blue Card</h3>
                        <div class="card-country">🇩🇪 Germany • Highly Qualified Worker</div>
                        <p class="card-description">Fast-track residence permit for university graduates with job offers in shortage occupations. Fastest route to permanent residence.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> Salary: €45,300+ (shortage jobs)</li>
                            <li><span class="feature-icon">✓</span> Processing: 6-8 weeks</li>
                            <li><span class="feature-icon">✓</span> PR in 21 months (with B1 German)</li>
                            <li><span class="feature-icon">✓</span> Family reunification included</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">€411 <span>fast-track</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Germany EU Blue Card', 'Work Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- Canada Express Entry -->
                    <div class="program-card" data-country="canada" data-time="extended" data-investment="medium">
                        <span class="card-badge badge-hot">High Demand</span>
                        <h3 class="card-title">Canada Express Entry</h3>
                        <div class="card-country">🇨🇦 Canada • Federal Skilled Worker</div>
                        <p class="card-description">Comprehensive Ranking System for skilled immigrants. CRS points based on age, education, language, and work experience.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> CRS score 500+ recommended</li>
                            <li><span class="feature-icon">✓</span> ITA within 6-12 months</li>
                            <li><span class="feature-icon">✓</span> PR status upon arrival</li>
                            <li><span class="feature-icon">✓</span> Universal healthcare access</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">CAD $1,365 <span>+ RPRF</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Canada Express Entry', 'Work Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- Australia Skilled Independent -->
                    <div class="program-card" data-country="australia" data-time="extended" data-investment="medium">
                        <span class="card-badge badge-new">2025 Updated</span>
                        <h3 class="card-title">Australia Subclass 189</h3>
                        <div class="card-country">🇦🇺 Australia • Skilled Independent</div>
                        <p class="card-description">Permanent visa for skilled workers not sponsored by employer or family. Points-based system with occupation lists.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> Age 18-45 required</li>
                            <li><span class="feature-icon">✓</span> English test mandatory (IELTS/PTE)</li>
                            <li><span class="feature-icon">✓</span> Skills assessment required</li>
                            <li><span class="feature-icon">✓</span> EOI submission via SkillSelect</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">AUD $4,640 <span>+ assessments</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Australia Subclass 189', 'Work Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- UK Skilled Worker Visa -->
                    <div class="program-card" data-country="uk" data-time="standard" data-investment="medium">
                        <h3 class="card-title">UK Skilled Worker Visa</h3>
                        <div class="card-country">🇬🇧 United Kingdom • Tier 2 General</div>
                        <p class="card-description">Work visa requiring sponsorship from UK employer with valid sponsor license. Must meet salary and English requirements.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> Job offer from licensed sponsor</li>
                            <li><span class="feature-icon">✓</span> Minimum salary: £26,200</li>
                            <li><span class="feature-icon">✓</span> English B1 level required</li>
                            <li><span class="feature-icon">✓</span> 5 years route to settlement</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">£719 <span>+ healthcare</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('UK Skilled Worker Visa', 'Work Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- USA H-1B Specialty Occupation -->
                    <div class="program-card" data-country="usa" data-time="standard" data-investment="medium">
                        <span class="card-badge badge-premium">Lottery System</span>
                        <h3 class="card-title">USA H-1B Visa</h3>
                        <div class="card-country">🇺🇸 United States • Specialty Occupation</div>
                        <p class="card-description">Temporary work visa for specialty occupations requiring bachelor's degree. Annual cap of 85,000 with lottery selection.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> Bachelor's degree minimum</li>
                            <li><span class="feature-icon">✓</span> Employer sponsorship required</li>
                            <li><span class="feature-icon">✓</span> March registration period</li>
                            <li><span class="feature-icon">✓</span> 3-year duration, renewable</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">$460 <span>+ fees</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('USA H-1B Visa', 'Work Visa')">Apply Now</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- STUDY PROGRAMS -->
            <div id="study" class="tab-content">
                <div class="programs-grid" id="studyGrid">
                    <!-- Germany Student Visa -->
                    <div class="program-card" data-country="germany" data-time="standard" data-investment="low">
                        <span class="card-badge badge-hot">No Tuition</span>
                        <h3 class="card-title">Germany Student Visa</h3>
                        <div class="card-country">🇩🇪 Germany • Higher Education</div>
                        <p class="card-description">Study at world-class public universities with NO tuition fees. Work 20 hours/week during studies, 18 months post-study work visa.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> €11,208 blocked account required</li>
                            <li><span class="feature-icon">✓</span> University admission letter</li>
                            <li><span class="feature-icon">✓</span> German/English proficiency proof</li>
                            <li><span class="feature-icon">✓</span> 18-month job search visa after graduation</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">€75 <span>visa fee</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Germany Student Visa', 'Study Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- Canada Study Permit -->
                    <div class="program-card" data-country="canada" data-time="fast" data-investment="medium">
                        <span class="card-badge badge-new">SDS Stream</span>
                        <h3 class="card-title">Canada Study Permit</h3>
                        <div class="card-country">🇨🇦 Canada • SDS & Regular</div>
                        <p class="card-description">Study at DLI institutions with pathway to PGWP. Student Direct Stream for faster processing with upfront requirements.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> LOA from Designated Learning Institution</li>
                            <li><span class="feature-icon">✓</span> GIC: CAD $10,000 (SDS stream)</li>
                            <li><span class="feature-icon">✓</span> IELTS 6.0+ each band (SDS)</li>
                            <li><span class="feature-icon">✓</span> PGWP: 1-3 years post-graduation</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">CAD $150 <span>+ GIC</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Canada Study Permit', 'Study Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- Australia Student Visa 500 -->
                    <div class="program-card" data-country="australia" data-time="standard" data-investment="high">
                        <h3 class="card-title">Australia Subclass 500</h3>
                        <div class="card-country">🇦🇺 Australia • Student Visa</div>
                        <p class="card-description">Full-time study at CRICOS-registered institutions. Work 48 hours/fortnight during term, unlimited during breaks.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> COE from registered provider</li>
                            <li><span class="feature-icon">✓</span> Genuine Temporary Entrant requirement</li>
                            <li><span class="feature-icon">✓</span> OSHC health insurance mandatory</li>
                            <li><span class="feature-icon">✓</span> Post-study work visa available</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">AUD $710 <span>+ insurance</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Australia Student Visa 500', 'Study Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- UK Student Route -->
                    <div class="program-card" data-country="uk" data-time="fast" data-investment="high">
                        <h3 class="card-title">UK Student Route</h3>
                        <div class="card-country">🇬🇧 United Kingdom • Tier 4 General</div>
                        <p class="card-description">Study at licensed sponsor institutions with Graduate visa option. Work 20 hours/week during term time.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> CAS from licensed sponsor</li>
                            <li><span class="feature-icon">✓</span> Maintenance funds: £9,207 (London) / £7,347 (outside)</li>
                            <li><span class="feature-icon">✓</span> English B2 level for degree level</li>
                            <li><span class="feature-icon">✓</span> Graduate visa: 2 years (3 years PhD)</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">£490 <span>+ IHS</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('UK Student Route', 'Study Visa')">Apply Now</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- VISIT PROGRAMS -->
            <div id="visit" class="tab-content">
                <div class="programs-grid" id="visitGrid">
                    <!-- Schengen Tourist -->
                    <div class="program-card" data-country="germany" data-time="fast" data-investment="low">
                        <span class="card-badge badge-hot">Multi-Entry</span>
                        <h3 class="card-title">Schengen Tourist Visa</h3>
                        <div class="card-country">🇩🇪 Germany • Type C Short Stay</div>
                        <p class="card-description">Visit 27 Schengen countries with single visa. Maximum 90 days within 180-day period for tourism, business, or family visits.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> Valid for 90 days in 180-day period</li>
                            <li><span class="feature-icon">✓</span> Travel insurance: €30,000 minimum</li>
                            <li><span class="feature-icon">✓</span> Proof of accommodation & funds</li>
                            <li><span class="feature-icon">✓</span> Multiple entry option available</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">€80 <span>adults</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Schengen Tourist Visa', 'Visit Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- Canada Visitor Visa -->
                    <div class="program-card" data-country="canada" data-time="standard" data-investment="low">
                        <h3 class="card-title">Canada Visitor Visa</h3>
                        <div class="card-country">🇨🇦 Canada • Temporary Resident</div>
                        <p class="card-description">Single or multiple entry visa for tourism, business, or family visits. Maximum 6 months per entry, extendable from within Canada.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> Valid up to 10 years (or passport expiry)</li>
                            <li><span class="feature-icon">✓</span> Maximum 6 months per visit</li>
                            <li><span class="feature-icon">✓</span> Biometrics required</li>
                            <li><span class="feature-icon">✓</span> Super Visa option for parents/grandparents</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">CAD $100 <span>+ biometrics</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Canada Visitor Visa', 'Visit Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- Australia Visitor 600 -->
                    <div class="program-card" data-country="australia" data-time="fast" data-investment="low">
                        <h3 class="card-title">Australia Visitor Visa 600</h3>
                        <div class="card-country">🇦🇺 Australia • Tourist Stream</div>
                        <p class="card-description">Visit for tourism, business, or family. 3, 6, or 12 months stay options. No work permitted, study limited to 3 months.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> Stay: 3, 6, or 12 months</li>
                            <li><span class="feature-icon">✓</span> Single or multiple entry</li>
                            <li><span class="feature-icon">✓</span> Online application available</li>
                            <li><span class="feature-icon">✓</span> Processing: 15-30 days</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">AUD $190 <span>base fee</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('Australia Visitor Visa 600', 'Visit Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- UK Standard Visitor -->
                    <div class="program-card" data-country="uk" data-time="standard" data-investment="low">
                        <h3 class="card-title">UK Standard Visitor Visa</h3>
                        <div class="card-country">🇬🇧 United Kingdom • Tourism & Business</div>
                        <p class="card-description">6 months maximum stay for tourism, business, or short courses. No work or access to public funds permitted.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> 6 months standard duration</li>
                            <li><span class="feature-icon">✓</span> 2, 5, or 10-year options available</li>
                            <li><span class="feature-icon">✓</span> Maximum 6 months per visit</li>
                            <li><span class="feature-icon">✓</span> Business activities permitted</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">£100 <span>6 months</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('UK Standard Visitor Visa', 'Visit Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- USA B1/B2 Visitor -->
                    <div class="program-card" data-country="usa" data-time="standard" data-investment="medium">
                        <span class="card-badge badge-premium">10-Year Validity</span>
                        <h3 class="card-title">USA B1/B2 Visitor Visa</h3>
                        <div class="card-country">🇺🇸 United States • Business & Tourism</div>
                        <p class="card-description">Combined visa for business (B1) and tourism/pleasure (B2). Typically issued for 10 years with maximum 6 months per entry.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> 10-year validity (most countries)</li>
                            <li><span class="feature-icon">✓</span> DS-160 online application</li>
                            <li><span class="feature-icon">✓</span> Embassy interview required</li>
                            <li><span class="feature-icon">✓</span> ESTA alternative for eligible countries</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">$185 <span>MRV fee</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('USA B1/B2 Visitor Visa', 'Visit Visa')">Apply Now</button>
                        </div>
                    </div>

                    <!-- New Zealand Visitor -->
                    <div class="program-card" data-country="newzealand" data-time="fast" data-investment="low">
                        <span class="card-badge badge-new">NZeTA Available</span>
                        <h3 class="card-title">New Zealand Visitor Visa</h3>
                        <div class="card-country">🇳🇿 New Zealand • Tourism & Business</div>
                        <p class="card-description">9 months maximum stay for tourism or business. NZeTA available for visa-waiver countries for stays under 3 months.</p>
                        <ul class="card-features">
                            <li><span class="feature-icon">✓</span> 9 months maximum per 18-month period</li>
                            <li><span class="feature-icon">✓</span> NZeTA: $17-23 (visa waiver)</li>
                            <li><span class="feature-icon">✓</span> Online application for visitor visa</li>
                            <li><span class="feature-icon">✓</span> Medical/character requirements</li>
                        </ul>
                        <div class="card-footer">
                            <div class="card-price">NZD $246 <span>visitor visa</span></div>
                            <button class="cta-btn" onclick="openApplicationForm('New Zealand Visitor Visa', 'Visit Visa')">Apply Now</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- APPLICATION MODAL -->
    <div class="modal-overlay" id="applicationModal">
        <div class="modal-container">
            <div class="modal-header">
                <h2>Visa Application & Evaluation</h2>
                <p>Complete your profile for a personalized eligibility assessment</p>
                <button class="modal-close" onclick="closeModal()">&times;</button>
            </div>
            
            <div class="modal-body">
                <!-- Selected Program Display -->
                <div class="selected-program-display">
                    <div class="label">Selected Program:</div>
                    <div class="value" id="selectedProgramName">Germany Opportunity Card</div>
                </div>

                <!-- Progress Steps -->
                <div class="form-progress">
                    <div class="progress-step active" id="step1-indicator">
                        <div class="step-number">1</div>
                        <div class="step-label">Personal Info</div>
                    </div>
                    <div class="progress-step" id="step2-indicator">
                        <div class="step-number">2</div>
                        <div class="step-label">Qualifications</div>
                    </div>
                    <div class="progress-step" id="step3-indicator">
                        <div class="step-number">3</div>
                        <div class="step-label">Documents</div>
                    </div>
                    <div class="progress-step" id="step4-indicator">
                        <div class="step-number">4</div>
                        <div class="step-label">Review</div>
                    </div>
                </div>

                <form id="visaApplicationForm">
                    <!-- STEP 1: Personal Information -->
                    <div class="form-section active" id="step1">
                        <div class="form-grid">
                            <div class="form-group">
                                <label>First Name <span class="required">*</span></label>
                                <input type="text" name="firstName" required placeholder="Enter your first name">
                            </div>
                            <div class="form-group">
                                <label>Last Name <span class="required">*</span></label>
                                <input type="text" name="lastName" required placeholder="Enter your last name">
                            </div>
                            <div class="form-group">
                                <label>Email Address <span class="required">*</span></label>
                                <input type="email" name="email" required placeholder="your.email@example.com">
                            </div>
                            <div class="form-group">
                                <label>Phone Number <span class="required">*</span></label>
                                <input type="tel" name="phone" required placeholder="+1 (555) 000-0000">
                            </div>
                            <div class="form-group">
                                <label>Date of Birth <span class="required">*</span></label>
                                <input type="date" name="dob" required>
                            </div>
                            <div class="form-group">
                                <label>Nationality <span class="required">*</span></label>
                                <select name="nationality" required>
                                    <option value="">Select nationality</option>
                                    <option value="india">India</option>
                                    <option value="nigeria">Nigeria</option>
                                    <option value="pakistan">Pakistan</option>
                                    <option value="bangladesh">Bangladesh</option>
                                    <option value="philippines">Philippines</option>
                                    <option value="china">China</option>
                                    <option value="other">Other</option>
                                </select>
                            </div>
                            <div class="form-group full-width">
                                <label>Current Country of Residence <span class="required">*</span></label>
                                <input type="text" name="currentCountry" required placeholder="Where do you currently live?">
                            </div>
                        </div>
                    </div>

                    <!-- STEP 2: Qualifications -->
                    <div class="form-section" id="step2">
                        <div class="form-grid">
                            <div class="form-group">
                                <label>Highest Education <span class="required">*</span></label>
                                <select name="education" required>
                                    <option value="">Select education level</option>
                                    <option value="high-school">High School</option>
                                    <option value="diploma">Diploma/Certificate</option>
                                    <option value="bachelor">Bachelor's Degree</option>
                                    <option value="master">Master's Degree</option>
                                    <option value="phd">PhD/Doctorate</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Field of Study <span class="required">*</span></label>
                                <input type="text" name="fieldOfStudy" required placeholder="e.g., Computer Science, Nursing">
                            </div>
                            <div class="form-group">
                                <label>Years of Work Experience <span class="required">*</span></label>
                                <select name="experience" required>
                                    <option value="">Select experience</option>
                                    <option value="0-1">0-1 years</option>
                                    <option value="1-3">1-3 years</option>
                                    <option value="3-5">3-5 years</option>
                                    <option value="5-8">5-8 years</option>
                                    <option value="8+">8+ years</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Current Occupation <span class="required">*</span></label>
                                <input type="text" name="occupation" required placeholder="Your current job title">
                            </div>
                            <div class="form-group">
                                <label>English Proficiency <span class="required">*</span></label>
                                <select name="englishLevel" required>
                                    <option value="">Select level</option>
                                    <option value="basic">Basic</option>
                                    <option value="intermediate">Intermediate</option>
                                    <option value="advanced">Advanced</option>
                                    <option value="native">Native</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Have you taken IELTS/TOEFL? <span class="required">*</span></label>
                                <select name="testTaken" required>
                                    <option value="">Select option</option>
                                    <option value="yes-ielts">Yes - IELTS</option>
                                    <option value="yes-toefl">Yes - TOEFL</option>
                                    <option value="yes-other">Yes - Other</option>
                                    <option value="no">No</option>
                                    <option value="planning">Planning to take</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Marital Status <span class="required">*</span></label>
                                <select name="maritalStatus" required>
                                    <option value="">Select status</option>
                                    <option value="single">Single</option>
                                    <option value="married">Married</option>
                                    <option value="divorced">Divorced</option>
                                    <option value="widowed">Widowed</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Do you have children? <span class="required">*</span></label>
                                <select name="children" required>
                                    <option value="">Select option</option>
                                    <option value="0">No children</option>
                                    <option value="1">1 child</option>
                                    <option value="2">2 children</option>
                                    <option value="3+">3+ children</option>
                                </select>
                            </div>
                        </div>
                    </div>

                    <!-- STEP 3: Documents & Preferences -->
                    <div class="form-section" id="step3">
                        <div class="form-grid">
                            <div class="form-group">
                                <label>Do you have a valid passport? <span class="required">*</span></label>
                                <select name="hasPassport" required>
                                    <option value="">Select option</option>
                                    <option value="yes">Yes, valid for 6+ months</option>
                                    <option value="yes-expiring">Yes, expiring soon</option>
                                    <option value="no">No</option>
                                    <option value="applying">Applying for one</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Available Funds for Immigration <span class="required">*</span></label>
                                <select name="funds" required>
                                    <option value="">Select range</option>
                                    <option value="under-5k">Under $5,000</option>
                                    <option value="5k-10k">$5,000 - $10,000</option>
                                    <option value="10k-20k">$10,000 - $20,000</option>
                                    <option value="20k-50k">$20,000 - $50,000</option>
                                    <option value="50k+">$50,000+</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Preferred Timeline <span class="required">*</span></label>
                                <select name="timeline" required>
                                    <option value="">Select timeline</option>
                                    <option value="immediate">Immediate (ASAP)</option>
                                    <option value="3-months">Within 3 months</option>
                                    <option value="6-months">Within 6 months</option>
                                    <option value="1-year">Within 1 year</option>
                                    <option value="exploring">Just exploring options</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Have you been refused a visa before? <span class="required">*</span></label>
                                <select name="previousRefusal" required>
                                    <option value="">Select option</option>
                                    <option value="no">No, never</option>
                                    <option value="yes-immigration">Yes, immigration visa</option>
                                    <option value="yes-tourist">Yes, tourist visa</option>
                                    <option value="yes-other">Yes, other type</option>
                                </select>
                            </div>
                            <div class="form-group full-width">
                                <label>Additional Information / Questions</label>
                                <textarea name="additionalInfo" placeholder="Tell us more about your situation, specific requirements, or questions you have..."></textarea>
                            </div>
                        </div>
                    </div>

                    <!-- STEP 4: Review -->
                    <div class="form-section" id="step4">
                        <div style="background: #f9fafb; border-radius: 12px; padding: 30px; margin-bottom: 30px;">
                            <h3 style="color: #1e3c72; margin-bottom: 20px; font-size: 1.25rem;">Application Summary</h3>
                            <div id="reviewContent" style="color: #4b5563; line-height: 1.8;">
                                <!-- Populated by JavaScript -->
                            </div>
                        </div>
                        <div style="background: #fef3c7; border-left: 4px solid #f59e0b; padding: 20px; border-radius: 8px; margin-bottom: 30px;">
                            <p style="color: #92400e; font-size: 0.95rem; margin: 0;">
                                <strong>⚠️ Important:</strong> By submitting this application, you confirm that all information provided is accurate and complete. False information may result in application rejection.
                            </p>
                        </div>
                    </div>

                    <!-- Navigation Buttons -->
                    <div class="form-navigation">
                        <button type="button" class="btn-secondary" id="prevBtn" onclick="changeStep(-1)" style="visibility: hidden;">
                            ← Previous
                        </button>
                        <button type="button" class="btn-primary" id="nextBtn" onclick="changeStep(1)">
                            Next Step →
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- SUCCESS NOTIFICATION -->
    <div class="success-overlay" id="successNotification">
        <div class="success-card">
            <div class="success-icon">✓</div>
            <h2>Application Submitted Successfully!</h2>
            <p>Your visa evaluation form has been received. Our team will review your profile and contact you within 24 hours.</p>
            
            <div class="application-number-box">
                <div class="application-label">Your Application Number</div>
                <div class="application-number" id="appNumber">IMM-2024-78432</div>
            </div>

            <div class="success-details">
                <div class="detail-row">
                    <span class="detail-label">Program</span>
                    <span class="detail-value" id="successProgram">Germany Opportunity Card</span>
                </div>
                <div class="detail-row">
                    <span class="detail-label">Submitted On</span>
                    <span class="detail-value" id="successDate">March 13, 2026</span>
                </div>
                <div class="detail-row">
                    <span class="detail-label">Status</span>
                    <span class="detail-value" style="color: #10b981;">Under Review</span>
                </div>
            </div>

            <button class="btn-close-success" onclick="closeSuccessNotification()">
                Contact Your Verified Agent
            </button>
        </div>
    </div>

    <script>
        let currentStep = 1;
        const totalSteps = 4;
        let selectedProgramData = {
            name: '',
            type: ''
        };

        // Tab Switching
        function switchTab(tabName) {
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.remove('active');
            });
            
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            document.getElementById(tabName).classList.add('active');
            event.target.closest('.tab-btn').classList.add('active');
            
            resetFilters();
        }

        // Filter Programs
        function filterPrograms() {
            const country = document.getElementById('countryFilter').value;
            const time = document.getElementById('timeFilter').value;
            const investment = document.getElementById('investmentFilter').value;
            
            const activeTab = document.querySelector('.tab-content.active');
            const cards = activeTab.querySelectorAll('.program-card');
            
            cards.forEach(card => {
                const cardCountry = card.getAttribute('data-country');
                const cardTime = card.getAttribute('data-time');
                const cardInvestment = card.getAttribute('data-investment');
                
                let show = true;
                
                if (country !== 'all' && cardCountry !== country) show = false;
                if (time !== 'all' && cardTime !== time) show = false;
                if (investment !== 'all' && cardInvestment !== investment) show = false;
                
                card.style.display = show ? 'block' : 'none';
            });
            
            const visibleCards = activeTab.querySelectorAll('.program-card[style="display: block"], .program-card:not([style*="display: none"])');
            const grid = activeTab.querySelector('.programs-grid');
            
            const existingNoResults = activeTab.querySelector('.no-results');
            if (existingNoResults) existingNoResults.remove();
            
            if (visibleCards.length === 0) {
                grid.innerHTML += `
                    <div class="no-results" style="grid-column: 1/-1;">
                        <div class="no-results-icon">🔍</div>
                        <h3>No programs found</h3>
                        <p>Try adjusting your filters to see more options.</p>
                    </div>
                `;
            }
        }

        function resetFilters() {
            document.getElementById('countryFilter').value = 'all';
            document.getElementById('timeFilter').value = 'all';
            document.getElementById('investmentFilter').value = 'all';
            
            document.querySelectorAll('.program-card').forEach(card => {
                card.style.display = 'block';
            });
            
            document.querySelectorAll('.no-results').forEach(el => el.remove());
        }

        // Modal Functions
        function openApplicationForm(programName, programType) {
            selectedProgramData = { name: programName, type: programType };
            document.getElementById('selectedProgramName').textContent = programName;
            document.getElementById('applicationModal').classList.add('active');
            document.body.style.overflow = 'hidden';
            resetForm();
        }

        function closeModal() {
            document.getElementById('applicationModal').classList.remove('active');
            document.body.style.overflow = 'auto';
        }

        function resetForm() {
            currentStep = 1;
            document.getElementById('visaApplicationForm').reset();
            updateStepVisibility();
            updateProgressBar();
        }

        // Form Navigation
        function changeStep(direction) {
            if (direction === 1 && !validateCurrentStep()) {
                return;
            }

            currentStep += direction;
            
            if (currentStep > totalSteps) {
                submitApplication();
                return;
            }

            updateStepVisibility();
            updateProgressBar();
            
            if (currentStep === totalSteps) {
                populateReview();
            }
        }

        function updateStepVisibility() {
            document.querySelectorAll('.form-section').forEach((section, index) => {
                section.classList.toggle('active', index + 1 === currentStep);
            });

            document.getElementById('prevBtn').style.visibility = currentStep === 1 ? 'hidden' : 'visible';
            
            const nextBtn = document.getElementById('nextBtn');
            if (currentStep === totalSteps) {
                nextBtn.textContent = 'Submit Application →';
            } else {
                nextBtn.textContent = 'Next Step →';
            }
        }

        function updateProgressBar() {
            document.querySelectorAll('.progress-step').forEach((step, index) => {
                step.classList.remove('active', 'completed');
                if (index + 1 < currentStep) {
                    step.classList.add('completed');
                } else if (index + 1 === currentStep) {
                    step.classList.add('active');
                }
            });
        }

        function validateCurrentStep() {
            const currentSection = document.getElementById(`step${currentStep}`);
            const requiredFields = currentSection.querySelectorAll('[required]');
            let valid = true;

            requiredFields.forEach(field => {
                if (!field.value.trim()) {
                    valid = false;
                    field.style.borderColor = '#ef4444';
                    field.addEventListener('input', function() {
                        this.style.borderColor = '#e5e7eb';
                    }, { once: true });
                }
            });

            if (!valid) {
                alert('Please fill in all required fields before proceeding.');
            }

            return valid;
        }

        function populateReview() {
            const formData = new FormData(document.getElementById('visaApplicationForm'));
            const reviewContent = document.getElementById('reviewContent');
            
            reviewContent.innerHTML = `
                <p><strong>Program:</strong> ${selectedProgramData.name}</p>
                <p><strong>Name:</strong> ${formData.get('firstName')} ${formData.get('lastName')}</p>
                <p><strong>Email:</strong> ${formData.get('email')}</p>
                <p><strong>Phone:</strong> ${formData.get('phone')}</p>
                <p><strong>Nationality:</strong> ${formData.get('nationality')}</p>
                <p><strong>Education:</strong> ${formData.get('education')}</p>
                <p><strong>Experience:</strong> ${formData.get('experience')}</p>
                <p><strong>English Level:</strong> ${formData.get('englishLevel')}</p>
                <p><strong>Available Funds:</strong> ${formData.get('funds')}</p>
                <p><strong>Timeline:</strong> ${formData.get('timeline')}</p>
            `;
        }

        function submitApplication() {
            // Generate random application number
            const appNum = 'IMM-' + new Date().getFullYear() + '-' + Math.floor(10000 + Math.random() * 90000);
            
            // Set success notification data
            document.getElementById('appNumber').textContent = appNum;
            document.getElementById('successProgram').textContent = selectedProgramData.name;
            document.getElementById('success
p
