import React, { useState } from 'react';
import { Download, Plus, Trash2, Eye, Edit, Mail, Phone, MapPin, Linkedin, Briefcase, GraduationCap, Award } from 'lucide-react';

export default function CVBuilderApp() {
  const [step, setStep] = useState('edit'); // 'edit' or 'preview'
  const [cv, setCv] = useState({
    name: '',
    email: '',
    phone: '',
    location: '',
    linkedin: '',
    summary: '',
    experience: [],
    education: [],
    skills: [],
    certifications: []
  });

  const [currentSkill, setCurrentSkill] = useState('');
  const [currentCert, setCurrentCert] = useState('');

  const updateField = (field, value) => {
    setCv({ ...cv, [field]: value });
  };

  const addExperience = () => {
    setCv({
      ...cv,
      experience: [...cv.experience, {
        title: '',
        company: '',
        location: '',
        dates: '',
        achievements: ['']
      }]
    });
  };

  const updateExperience = (index, field, value) => {
    const newExp = [...cv.experience];
    newExp[index][field] = value;
    setCv({ ...cv, experience: newExp });
  };

  const updateAchievement = (expIndex, achIndex, value) => {
    const newExp = [...cv.experience];
    newExp[expIndex].achievements[achIndex] = value;
    setCv({ ...cv, experience: newExp });
  };

  const addAchievement = (expIndex) => {
    const newExp = [...cv.experience];
    newExp[expIndex].achievements.push('');
    setCv({ ...cv, experience: newExp });
  };

  const removeAchievement = (expIndex, achIndex) => {
    const newExp = [...cv.experience];
    newExp[expIndex].achievements = newExp[expIndex].achievements.filter((_, i) => i !== achIndex);
    setCv({ ...cv, experience: newExp });
  };

  const removeExperience = (index) => {
    setCv({ ...cv, experience: cv.experience.filter((_, i) => i !== index) });
  };

  const addEducation = () => {
    setCv({
      ...cv,
      education: [...cv.education, { qualification: '', institution: '', year: '' }]
    });
  };

  const updateEducation = (index, field, value) => {
    const newEdu = [...cv.education];
    newEdu[index][field] = value;
    setCv({ ...cv, education: newEdu });
  };

  const removeEducation = (index) => {
    setCv({ ...cv, education: cv.education.filter((_, i) => i !== index) });
  };

  const addSkill = () => {
    if (currentSkill.trim()) {
      setCv({ ...cv, skills: [...cv.skills, currentSkill.trim()] });
      setCurrentSkill('');
    }
  };

  const removeSkill = (index) => {
    setCv({ ...cv, skills: cv.skills.filter((_, i) => i !== index) });
  };

  const addCertification = () => {
    if (currentCert.trim()) {
      setCv({ ...cv, certifications: [...cv.certifications, currentCert.trim()] });
      setCurrentCert('');
    }
  };

  const removeCertification = (index) => {
    setCv({ ...cv, certifications: cv.certifications.filter((_, i) => i !== index) });
  };

  const handleDownload = () => {
    window.print();
  };

  const isComplete = () => {
    return cv.name && cv.email && cv.phone && cv.summary && 
           cv.experience.length > 0 && cv.education.length > 0;
  };

  if (step === 'preview') {
    return (
      <div className="min-h-screen bg-gray-50">
        <div className="print:hidden bg-white border-b shadow-sm sticky top-0 z-50">
          <div className="max-w-5xl mx-auto px-6 py-4 flex justify-between items-center">
            <h1 className="text-xl font-bold text-gray-800">Your Professional CV</h1>
            <div className="flex gap-3">
              <button
                onClick={() => setStep('edit')}
                className="px-4 py-2 border border-gray-300 rounded-lg font-semibold hover:bg-gray-50 flex items-center gap-2"
              >
                <Edit size={18} /> Edit CV
              </button>
              <button
                onClick={handleDownload}
                className="px-6 py-2 bg-green-600 text-white rounded-lg font-semibold hover:bg-green-700 flex items-center gap-2"
              >
                <Download size={18} /> Download PDF
              </button>
            </div>
          </div>
        </div>

        <div className="max-w-5xl mx-auto p-6">
          <div className="bg-white shadow-2xl rounded-lg overflow-hidden print:shadow-none print:rounded-none">
            {/* CV Preview */}
            <div className="relative bg-gradient-to-r from-slate-800 via-slate-700 to-slate-800 text-white p-10">
              <h1 className="text-4xl font-bold mb-4">{cv.name || 'Your Name'}</h1>
              <div className="grid grid-cols-1 md:grid-cols-2 gap-3 text-sm">
                {cv.email && (
                  <div className="flex items-center gap-2">
                    <Mail size={16} className="text-blue-300" />
                    <span>{cv.email}</span>
                  </div>
                )}
                {cv.phone && (
                  <div className="flex items-center gap-2">
                    <Phone size={16} className="text-blue-300" />
                    <span>{cv.phone}</span>
                  </div>
                )}
                {cv.location && (
                  <div className="flex items-center gap-2">
                    <MapPin size={16} className="text-blue-300" />
                    <span>{cv.location}</span>
                  </div>
                )}
                {cv.linkedin && (
                  <div className="flex items-center gap-2">
                    <Linkedin size={16} className="text-blue-300" />
                    <span>{cv.linkedin}</span>
                  </div>
                )}
              </div>
            </div>

            {cv.summary && (
              <div className="p-10 bg-gradient-to-r from-blue-50 to-slate-50 border-l-4 border-blue-600">
                <h2 className="text-2xl font-bold text-slate-800 mb-4 flex items-center gap-2">
                  <div className="w-1 h-8 bg-blue-600 rounded"></div>
                  Professional Summary
                </h2>
                <p className="text-slate-700 leading-relaxed text-lg">{cv.summary}</p>
              </div>
            )}

            {cv.experience.length > 0 && (
              <div className="p-10">
                <h2 className="text-2xl font-bold text-slate-800 flex items-center gap-3 mb-6">
                  <Briefcase className="text-blue-600" size={28} />
                  Professional Experience
                </h2>
                {cv.experience.map((job, index) => (
                  <div key={index} className="mb-8 last:mb-0 relative pl-8 border-l-2 border-slate-200">
                    <div className="absolute -left-2 top-0 w-4 h-4 bg-blue-600 rounded-full"></div>
                    <div className="mb-3">
                      <h3 className="text-xl font-bold text-slate-800">{job.title}</h3>
                      <p className="text-blue-700 font-semibold text-lg">{job.company}</p>
                      {job.location && <p className="text-slate-600 text-sm">{job.location}</p>}
                      <p className="text-slate-600 font-medium bg-slate-100 px-3 py-1 rounded inline-block mt-1">{job.dates}</p>
                    </div>
                    <ul className="space-y-2 mt-4">
                      {job.achievements.filter(a => a.trim()).map((achievement, i) => (
                        <li key={i} className="text-slate-700 flex gap-3 items-start">
                          <span className="text-blue-600 font-bold mt-1">▸</span>
                          <span className="flex-1">{achievement}</span>
                        </li>
                      ))}
                    </ul>
                  </div>
                ))}
              </div>
            )}

            {cv.education.length > 0 && (
              <div className="p-10 bg-slate-50">
                <h2 className="text-2xl font-bold text-slate-800 flex items-center gap-3 mb-6">
                  <GraduationCap className="text-blue-600" size={28} />
                  Education & Qualifications
                </h2>
                <div className="space-y-4">
                  {cv.education.map((edu, index) => (
                    <div key={index} className="bg-white p-5 rounded-lg shadow-sm border border-slate-200 flex justify-between items-center">
                      <div>
                        <h3 className="font-bold text-slate-800 text-lg">{edu.qualification}</h3>
                        <p className="text-slate-600 font-medium">{edu.institution}</p>
                      </div>
                      <span className="text-blue-700 font-bold bg-blue-50 px-4 py-2 rounded">{edu.year}</span>
                    </div>
                  ))}
                </div>
              </div>
            )}

            {cv.skills.length > 0 && (
              <div className="p-10">
                <h2 className="text-2xl font-bold text-slate-800 mb-6 flex items-center gap-3">
                  <div className="w-8 h-8 bg-blue-600 rounded flex items-center justify-center">
                    <Award className="text-white" size={20} />
                  </div>
                  Key Skills
                </h2>
                <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3">
                  {cv.skills.map((skill, index) => (
                    <div key={index} className="bg-gradient-to-br from-blue-50 to-slate-50 border border-blue-200 px-4 py-3 rounded-lg text-slate-800 font-medium text-center">
                      {skill}
                    </div>
                  ))}
                </div>
              </div>
            )}

            {cv.certifications.length > 0 && (
              <div className="p-10 bg-slate-50 border-t-2 border-slate-200">
                <h2 className="text-2xl font-bold text-slate-800 mb-6 flex items-center gap-2">
                  <div className="w-1 h-8 bg-blue-600 rounded"></div>
                  Certifications & Professional Memberships
                </h2>
                <ul className="space-y-3">
                  {cv.certifications.map((cert, index) => (
                    <li key={index} className="text-slate-700 flex gap-3 items-start">
                      <span className="text-blue-600 font-bold text-xl">✓</span>
                      <span className="flex-1 font-medium">{cert}</span>
                    </li>
                  ))}
                </ul>
              </div>
            )}

            <div className="p-6 bg-slate-800 text-slate-300 text-center text-sm">
              <p>References available upon request</p>
            </div>
          </div>
        </div>

        <style>{`
          @media print {
            body { margin: 0; padding: 0; }
            .print\\:hidden { display: none !important; }
            .print\\:shadow-none { box-shadow: none !important; }
            .print\\:rounded-none { border-radius: 0 !important; }
          }
          @page { margin: 0.5cm; }
        `}</style>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-slate-100">
      <div className="bg-white border-b shadow-sm">
        <div className="max-w-4xl mx-auto px-6 py-4">
          <h1 className="text-2xl font-bold text-gray-800">🇳🇿 NZ CV Builder</h1>
          <p className="text-gray-600 text-sm mt-1">Create your professional New Zealand CV in minutes</p>
        </div>
      </div>

      <div className="max-w-4xl mx-auto p-6">
        <div className="bg-white rounded-xl shadow-lg p-8">
          {/* Personal Details */}
          <div className="mb-8">
            <h2 className="text-xl font-bold text-gray-800 mb-4 flex items-center gap-2">
              <div className="w-1 h-6 bg-blue-600 rounded"></div>
              Personal Details
            </h2>
            <div className="grid md:grid-cols-2 gap-4">
              <div>
                <label className="block text-sm font-semibold text-gray-700 mb-2">Full Name *</label>
                <input
                  type="text"
                  value={cv.name}
                  onChange={(e) => updateField('name', e.target.value)}
                  placeholder="John Smith"
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
              </div>
              <div>
                <label className="block text-sm font-semibold text-gray-700 mb-2">Email *</label>
                <input
                  type="email"
                  value={cv.email}
                  onChange={(e) => updateField('email', e.target.value)}
                  placeholder="john.smith@example.com"
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
              </div>
              <div>
                <label className="block text-sm font-semibold text-gray-700 mb-2">Phone *</label>
                <input
                  type="tel"
                  value={cv.phone}
                  onChange={(e) => updateField('phone', e.target.value)}
                  placeholder="021 XXX XXXX"
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
              </div>
              <div>
                <label className="block text-sm font-semibold text-gray-700 mb-2">Location</label>
                <input
                  type="text"
                  value={cv.location}
                  onChange={(e) => updateField('location', e.target.value)}
                  placeholder="Auckland, New Zealand"
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
              </div>
              <div className="md:col-span-2">
                <label className="block text-sm font-semibold text-gray-700 mb-2">LinkedIn Profile</label>
                <input
                  type="text"
                  value={cv.linkedin}
                  onChange={(e) => updateField('linkedin', e.target.value)}
                  placeholder="linkedin.com/in/yourprofile"
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
              </div>
            </div>
          </div>

          {/* Professional Summary */}
          <div className="mb-8">
            <h2 className="text-xl font-bold text-gray-800 mb-4 flex items-center gap-2">
              <div className="w-1 h-6 bg-blue-600 rounded"></div>
              Professional Summary *
            </h2>
            <textarea
              value={cv.summary}
              onChange={(e) => updateField('summary', e.target.value)}
              placeholder="Write 2-3 sentences highlighting your key experience, skills, and what you bring to the role..."
              rows="4"
              className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            />
            <p className="text-sm text-gray-500 mt-2">Tip: Focus on results and what makes you stand out</p>
          </div>

          {/* Experience */}
          <div className="mb-8">
            <div className="flex justify-between items-center mb-4">
              <h2 className="text-xl font-bold text-gray-800 flex items-center gap-2">
                <div className="w-1 h-6 bg-blue-600 rounded"></div>
                Professional Experience *
              </h2>
              <button
                onClick={addExperience}
                className="px-4 py-2 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700 flex items-center gap-2"
              >
                <Plus size={18} /> Add Role
              </button>
            </div>

            {cv.experience.map((job, index) => (
              <div key={index} className="mb-6 p-6 bg-slate-50 rounded-lg border border-slate-200">
                <div className="flex justify-between items-start mb-4">
                  <h3 className="font-bold text-gray-800">Role {index + 1}</h3>
                  <button
                    onClick={() => removeExperience(index)}
                    className="text-red-600 hover:text-red-800 hover:bg-red-50 p-2 rounded"
                  >
                    <Trash2 size={18} />
                  </button>
                </div>
                <div className="grid md:grid-cols-2 gap-4 mb-4">
                  <input
                    type="text"
                    value={job.title}
                    onChange={(e) => updateExperience(index, 'title', e.target.value)}
                    placeholder="Job Title"
                    className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                  <input
                    type="text"
                    value={job.company}
                    onChange={(e) => updateExperience(index, 'company', e.target.value)}
                    placeholder="Company Name"
                    className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                  <input
                    type="text"
                    value={job.location}
                    onChange={(e) => updateExperience(index, 'location', e.target.value)}
                    placeholder="City"
                    className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                  <input
                    type="text"
                    value={job.dates}
                    onChange={(e) => updateExperience(index, 'dates', e.target.value)}
                    placeholder="Jan 2020 - Present"
                    className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                </div>
                <div>
                  <label className="block text-sm font-semibold text-gray-700 mb-2">Key Achievements</label>
                  {job.achievements.map((ach, achIndex) => (
                    <div key={achIndex} className="flex gap-2 mb-2">
                      <input
                        type="text"
                        value={ach}
                        onChange={(e) => updateAchievement(index, achIndex, e.target.value)}
                        placeholder="Quantifiable achievement with specific results..."
                        className="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                      />
                      {job.achievements.length > 1 && (
                        <button
                          onClick={() => removeAchievement(index, achIndex)}
                          className="text-red-600 hover:bg-red-50 px-3 rounded"
                        >
                          <Trash2 size={18} />
                        </button>
                      )}
                    </div>
                  ))}
                  <button
                    onClick={() => addAchievement(index)}
                    className="text-blue-600 hover:text-blue-700 text-sm font-semibold mt-2"
                  >
                    + Add Achievement
                  </button>
                </div>
              </div>
            ))}

            {cv.experience.length === 0 && (
              <div className="text-center py-8 bg-slate-50 rounded-lg border-2 border-dashed border-slate-300">
                <p className="text-gray-500 mb-3">No experience added yet</p>
                <button
                  onClick={addExperience}
                  className="px-6 py-2 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700"
                >
                  Add Your First Role
                </button>
              </div>
            )}
          </div>

          {/* Education */}
          <div className="mb-8">
            <div className="flex justify-between items-center mb-4">
              <h2 className="text-xl font-bold text-gray-800 flex items-center gap-2">
                <div className="w-1 h-6 bg-blue-600 rounded"></div>
                Education *
              </h2>
              <button
                onClick={addEducation}
                className="px-4 py-2 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700 flex items-center gap-2"
              >
                <Plus size={18} /> Add Education
              </button>
            </div>

            {cv.education.map((edu, index) => (
              <div key={index} className="mb-4 p-4 bg-slate-50 rounded-lg border border-slate-200 flex gap-4 items-start">
                <div className="flex-1 grid md:grid-cols-3 gap-3">
                  <input
                    type="text"
                    value={edu.qualification}
                    onChange={(e) => updateEducation(index, 'qualification', e.target.value)}
                    placeholder="Degree/Qualification"
                    className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                  <input
                    type="text"
                    value={edu.institution}
                    onChange={(e) => updateEducation(index, 'institution', e.target.value)}
                    placeholder="University/Institution"
                    className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                  <input
                    type="text"
                    value={edu.year}
                    onChange={(e) => updateEducation(index, 'year', e.target.value)}
                    placeholder="Year"
                    className="px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                </div>
                <button
                  onClick={() => removeEducation(index)}
                  className="text-red-600 hover:bg-red-50 p-2 rounded"
                >
                  <Trash2 size={18} />
                </button>
              </div>
            ))}

            {cv.education.length === 0 && (
              <div className="text-center py-8 bg-slate-50 rounded-lg border-2 border-dashed border-slate-300">
                <p className="text-gray-500 mb-3">No education added yet</p>
                <button
                  onClick={addEducation}
                  className="px-6 py-2 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700"
                >
                  Add Education
                </button>
              </div>
            )}
          </div>

          {/* Skills */}
          <div className="mb-8">
            <h2 className="text-xl font-bold text-gray-800 mb-4 flex items-center gap-2">
              <div className="w-1 h-6 bg-blue-600 rounded"></div>
              Key Skills
            </h2>
            <div className="flex gap-2 mb-4">
              <input
                type="text"
                value={currentSkill}
                onChange={(e) => setCurrentSkill(e.target.value)}
                onKeyPress={(e) => e.key === 'Enter' && addSkill()}
                placeholder="Type a skill and press Enter"
                className="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
              />
              <button
                onClick={addSkill}
                className="px-6 py-2 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700"
              >
                Add
              </button>
            </div>
            <div className="flex flex-wrap gap-2">
              {cv.skills.map((skill, index) => (
                <div key={index} className="bg-blue-100 border border-blue-300 px-4 py-2 rounded-lg flex items-center gap-2">
                  <span className="text-gray-800 font-medium">{skill}</span>
                  <button
                    onClick={() => removeSkill(index)}
                    className="text-red-600 hover:text-red-800"
                  >
                    ×
                  </button>
                </div>
              ))}
            </div>
          </div>

          {/* Certifications */}
          <div className="mb-8">
            <h2 className="text-xl font-bold text-gray-800 mb-4 flex items-center gap-2">
              <div className="w-1 h-6 bg-blue-600 rounded"></div>
              Certifications & Memberships
            </h2>
            <div className="flex gap-2 mb-4">
              <input
                type="text"
                value={currentCert}
                onChange={(e) => setCurrentCert(e.target.value)}
                onKeyPress={(e) => e.key === 'Enter' && addCertification()}
                placeholder="Add certification or membership"
                className="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
              />
              <button
                onClick={addCertification}
                className="px-6 py-2 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700"
              >
                Add
              </button>
            </div>
            <div className="space-y-2">
              {cv.certifications.map((cert, index) => (
                <div key={index} className="bg-slate-50 px-4 py-3 rounded-lg flex items-center justify-between">
                  <span className="text-gray-800">{cert}</span>
                  <button
                    onClick={() => removeCertification(index)}
                    className="text-red-600 hover:bg-red-50 p-2 rounded"
                  >
                    <Trash2 size={18} />
                  </button>
                </div>
              ))}
            </div>
          </div>

          {/* Preview Button */}
          <div className="flex justify-end gap-4 pt-6 border-t">
            {!isComplete() && (
              <p className="text-amber-600 text-sm self-center">
                * Please fill in all required fields
              </p>
            )}
            <button
              onClick={() => setStep('preview')}
              disabled={!isComplete()}
              className={`px-8 py-3 rounded-lg font-bold text-lg flex items-center gap-2 ${
                isComplete()
                  ? 'bg-blue-600 text-white hover:bg-blue-700'
                  : 'bg-gray-300 text-gray-500 cursor-not-allowed'
              }`}
            >
              <Eye size={20} /> Preview & Download CV
            </button>
          </div>
        </div>

        {/* Tips Section */}
        <div className="mt-6 bg-white rounded-xl shadow-lg p-6">
          <h3 className="font-bold text-gray-800 mb-3 flex items-center gap-2">
            <span className="text-2xl">💡</span> Quick Tips for Your NZ CV
          </h3>
          <ul className="space-y-2 text-sm text-gray-700">
            <li className="flex gap-2"><span className="text-blue-600">▸</span> Use specific numbers and results in your achievements</li>
            <li className="flex gap-2"><span className="text-blue-600">▸</span> Keep it to 1-2 pages maximum</li>
            <li className="flex gap-2"><span className="text-blue-600">▸</span> Focus on what you achieved, not just what you did</li>
            <li className="flex gap-2"><span className="text-blue-600">▸</span> Tailor your CV for each job application</li>
          </ul>
        </div>
      </div>
    </div>
  );
}